# Attribute order, item variants and catalogue links: design

Date: 2026-12-04 · Status: agreed with the owner in conversation, not yet implemented.

## Why

Feedback on the Reddit post (see `docs/reddit/replies.txt`):

- Cap collectors collect caps that look **identical from the front** but have a different **skirt text** (the print
  around the edge). The photo match can't tell them apart. So today Coffer would add +1 to the wrong entry.
- Collectors use **crowncaps.info**. It has no public API, and its terms forbid copying, scraping or bulk-downloading
  its data. The most Coffer can offer is a per-item **link to the item's catalogue page**, storing only the ID or link.

Everything here must stay **general**: it must not be hard-wired to caps. A new item type gets the same features by
configuring it in the Manager. **The app must not need an update** when a type's configuration changes. All
type-specific words (attribute names, the catalogue name) come from the backend and Manager, inside general,
translated app sentences.

## The three parts (implement in this order, one milestone commit each)

1. **Attribute order replaces the `Primary` flag.**
2. **A catalogue reference attribute on every item type.**
3. **Variants in a collection**, configured per collection by its owner.

---

## Part 1: Attribute order replaces `Primary`

### Behaviour

- The `Primary` flag on attributes is **removed**.
- Each item type's attributes have an **order** that the admin sets in the Manager.
- Anything that used "the primary attribute" now uses **the first attribute in order** (the *name attribute*):
  - item titles,
  - "always required",
  - sorting the primary attribute first,
  - the activity and news titles,
  - the feed title.
- Every list of attributes the API returns is **ordered** by `SortOrder`, then `Id`. The app shows fields, details
  and filters in that order.

### Data

- `attributes.sort_order integer NOT NULL`. Migration:
  - Per type, number the attributes 0..n, ordered by `"primary" DESC, id`. Today's primary attribute therefore
    becomes first.
  - Then `ALTER TABLE attributes DROP COLUMN "primary"`.
  - Migration file: `src/startup/attribute_order_variants_catalogue_migration.sql`. It is idempotent
    (`IF NOT EXISTS`, guarded `DO` blocks) and holds all three parts in sections. It is hand-run as before.
  - It must also be applied to `coffer.sql` (the fresh schema) and to the dev seed.
- Domain:
  - `Attribute.SortOrder` (int). Remove `Attribute.Primary`.
  - `AttributeRules`:
    - `Ordered(IEnumerable<Attribute>)`: by `SortOrder`, then `Id`.
    - `NameAttribute(IEnumerable<Attribute>)`: the first of `Ordered`, or null.
    - `IsRequired(Attribute a, int? nameAttributeId)`: `a.Id == nameAttributeId || a.Required`. The catalogue
      reference is never required (part 2).

### Code that uses `Primary` today (all must change)

| Where | Change |
|---|---|
| `Coffer.BusinessLogic/Activity/ActivityQueryService.cs:125` | The title comes from the name attribute of each item's type. |
| `Coffer.BusinessLogic/News/NewsLinkTargets.cs:53` | Same. |
| `Coffer.DataAccess/Repositories/ItemsRepository.cs:78` | Same. |
| `Coffer.BusinessLogic/Pending/PendingItemService.cs` `RequiredAttributes.Missing` | Use `IsRequired(a, nameId)`; order by `Ordered`. |
| `Coffer.BusinessLogic/ItemTypes/ItemTypeAdminService.cs` | Remove `Primary` from `AttributeInput` and `AdminAttributeDto`; add `SortOrder` to the DTO. Remove `ClearPrimaryAsync`. A new attribute gets `SortOrder = max + 1`. The publish blocker `itemTypeNeedsPrimaryAttribute` becomes `itemTypeNeedsNameAttribute`: the type needs at least one attribute, and the first must not be the catalogue reference. |
| `Coffer.BusinessLogic/ItemTypes/ItemTypePublishing.cs:67` | New message: "put the attribute that names the items first". |
| Collection type loading (the API that sends `attributes` to the app) | Order `Attributes` by `SortOrder`, then `Id`. |
| `Coffer.Manager/itemtypes/view.py`, `formatting.py` | Remove the Primary checkbox and column. Add an order column ("#"), with **Move up** and **Move down** buttons on the attribute table. The first row is marked "names the items". Update the blocker text. |
| App `types/entities/attribute.ts` | Remove `primary`; add `sortOrder: number`. |
| App `utils/required_fields.ts` | `isRequired(attribute, nameAttributeId)`. Rank by order. |
| App `utils/data_access_utils.ts:93, 117`, `app/review/index.tsx:222`, `collection_list_filter_bottomsheet.tsx:280` | Use the first attribute by `sortOrder`. Add one helper, `nameAttributeOf(attributes)`, in `utils/`, used everywhere. |

### New Manager endpoint

`PUT {item-type admin route}/{typeId}/Attributes/Order`, body `{ "attributeIds": [int] }`. It goes on the same
controller as `POST {id}/Attributes`.

- The IDs must be exactly the type's attributes; otherwise error `attributeOrderMismatch`.
- The first ID must not be the catalogue reference; otherwise error `nameAttributeCannotBeCatalogue`.
- It saves `SortOrder` = index and writes an audit entry `attribute.order` with the before and after lists.
- The Manager calls it after each Move up or Move down, with the whole new order.

### Tests

- Backend:
  - The migration's ordering rule works on a SQLite fixture.
  - The order endpoint: success, mismatch, catalogue first, a non-admin gets 403.
  - Required-attribute checks use the first attribute.
  - The publish blocker.
  - The activity, news and feed titles use the first attribute.
- Manager: moving rows sends the right list, and the blocker text is right.
- App (`node --test`): `nameAttributeOf`, `isRequired` and the ranking.

---

## Part 2: Catalogue reference attribute

### Behaviour

- **Every item type has exactly one catalogue reference attribute.**
  - The type must have it. For users, filling it is **optional**.
  - Each item type supports **one** catalogue, set in the Manager: its name, its link pattern and an optional search
    link.
  - For caps: catalogue "crowncaps.info", link pattern `https://www.crowncaps.info/caps/{id}`, search link
    `https://www.crowncaps.info/caps/search`.
- The user can enter either:
  - **an ID** in the type's catalogue, e.g. `380730`, which only works if the type has a link pattern; or
  - **a full link** to the item's page in **any** catalogue (http or https).
- If a pasted link fits the type's link pattern, only the ID is stored. Pasting
  `https://www.crowncaps.info/caps/380730` stores `380730`.
- The item page shows the reference with an **Open** button that opens the page in the browser.
  - It shows on the owner's item page, on other users' item pages and in market listing details. The reference is
    public, like other attributes.
- Coffer never fetches anything from the catalogue.

### Data

- New `AttributeType.CatalogueReference = 7`. Add it in C#, in the app's `AttributeDataTypes`, and in the Manager's
  `DATA_TYPE_NAMES`.
- `collection_types` gains three nullable text columns:
  - `catalogue_name`, e.g. `crowncaps.info`. It is shown to users as is. It's a proper name, so it isn't translated.
  - `catalogue_url_template`: https only, and must contain `{id}` exactly once.
  - `catalogue_search_url`: https only.
- The value is stored in `item_attributes.value_string` (trimmed, at most 500 characters). An empty value means no
  row.
- Migration:
  - Add one `CatalogueReference` attribute to every type that has none: name `Catalogue reference`, hu translation
    `Katalógus hivatkozás`, `required = false`, `sort_order = max + 1`.
  - Set caps' three catalogue columns to the values above. Caps is matched by its existing id in the seed/DB; look
    it up, don't hard-code a guess.

### Backend rules

- `ItemTypeAdminService.CreateAsync` creates the catalogue attribute automatically, with the name and translation
  above.
- The catalogue attribute:
  - can't be deleted: `catalogueAttributeCannotBeDeleted`;
  - its type can't be changed, and no other attribute can be made `CatalogueReference`:
    `onlyOneCatalogueAttribute`;
  - `Required` is always stored false;
  - it can't be first in order (part 1).
- The admin can rename it and translate it, like any attribute.
- `ItemTypeInput` gains `CatalogueName`, `CatalogueUrlTemplate` and `CatalogueSearchUrl`. They are validated
  (https, `{id}` once): `catalogueTemplateInvalid` and `catalogueSearchUrlInvalid`.
- The public collection type JSON gains
  `catalogue: { name, urlTemplate, searchUrl } | null`. It is null when the name is not set.
- **Value validation** happens wherever item attributes are saved: item create and update, and the pending add.
  Add a `CatalogueReferences.Normalize(type, raw)` helper in BusinessLogic:
  1. Trim it. If empty: no value.
  2. If it starts with `http://` or `https://`, it must be an absolute URI of at most 500 characters; otherwise
     `catalogueReferenceInvalid`. If the type's template is set and the link fits it (same text before and after
     `{id}`, ignoring `www.` and a trailing `/`), store the extracted ID. Otherwise store the link.
  3. Otherwise it is an ID. It needs the type to have a template (else `catalogueNeedsLink`) and must match
     `^[A-Za-z0-9._-]{1,64}$` (else `catalogueReferenceInvalid`).
- The catalogue attribute is left out of the collection filter's attribute list and of variant settings (part 3).

### App (general wording; the type supplies the names)

- New pure helper `utils/catalogue.ts`:
  - `catalogueLink(value, catalogue)` returns `{ url, kind: "catalogue" | "link", host }` or null.
    - A link value opens as is, labelled with its host name.
    - An ID opens `urlTemplate.replace("{id}", encodeURIComponent(id))`.
  - `parseCatalogueInput(raw, catalogue)` mirrors the backend's `Normalize`, for live feedback.
- **Item details** (own, other user's, listing): a card titled with the attribute's (translated) name.
  - It shows the value: `{{catalogue}} · No. {{id}}`, or the link's host.
  - Its button is **Open in {{catalogue}}** for an ID, or **Open link** for a link. It calls `Linking.openURL`.
  - Note under it: "Opens the page in your browser. Coffer only stores the number or link."
- **Edit and review fields**: a text input labelled with the attribute name. Helper text:
  - With a template: "Enter the {{catalogue}} number, or paste a link to this item's page in any online catalogue."
  - Without one: "Paste a link to this item's page in an online catalogue."
  - Live result line: "Recognised: {{catalogue}} No. {{id}}", "Link to {{host}}", or the error text.
  - A **Find it on {{catalogue}}** link when `searchUrl` is set.
- All new strings are i18n keys in en and hu (no catalogue names in code). New error codes are added to `errors.json`
  en and hu, and to the error-code test list.

### Manager

The item-type editor gets a **Catalogue** section with three fields: name, link pattern (with the hint
"use {id} where the item's number goes") and search link. The attribute table shows the catalogue attribute with a
lock mark: it can't be deleted and its type is fixed.

### Tests

- Backend:
  - Auto-creation on a new type.
  - The migration adds one per type.
  - Delete, type change and second-catalogue refusals.
  - `Normalize`: ID with a template, ID without a template, a matching link becomes the ID, a foreign link is kept,
    `www`/trailing-slash variants, bad input, more than 500 characters.
  - The DTO's `catalogue` block.
- App:
  - `catalogueLink` and `parseCatalogueInput`, including encoding.
  - The i18n key check.
- Manager: the catalogue fields round-trip, and the catalogue attribute row is locked.

---

## Part 3: Variants

### Behaviour

- A collection's owner can **turn variants on** in the collection's **edit page**, in a separate section **at the
  top**. They choose:
  - **the attribute that tells variants apart**, e.g. *Skirt text*;
  - **the attributes that can differ between variants**, e.g. *Release year*. Everything else is **shared by all
    variants**, e.g. *Country*.
- Always per variant, whatever the settings: the attribute that tells variants apart, the catalogue reference,
  quantity, photo, description, private note and tags.
- **Review (photo add), with variants on:**
  - Choosing **new item**: unchanged.
  - Choosing **a match**: the match expands to list the variants of that cap. Each row shows the distinguishing
    value and the count, plus a last row **Different {{attribute}}**.
    - Picking a variant adds +N to it, as today.
    - Picking *Different…* opens the **new variant form**. Shared attributes are shown read-only and copied from the
      matched item. The distinguishing attribute (required), the attributes that can differ, the description and the
      catalogue reference are editable. It is saved as a new item in the same group.
  - A match that is not in a group yet works the same way: a list of one plus *Different…*.
- **Variants off:** everything works as today. Groups are kept, so turning variants back on restores them.
- **Collection list**, with variants on: a group shows as **one tile**.
  - It shows the earliest-acquired variant's photo and name.
  - It has a badge **{{count}} variants** and the total quantity.
  - A switch **Grouped / Show separately** is kept per collection on the device. The default is Grouped.
- **Item page** of a variant:
  - a section **Variants by {{attribute}}** listing the group's items (value and count; tap to open);
  - the shared attributes marked "Same for all variants".
- **Editing a shared attribute** on one variant updates all variants in the group.
- **Editing the distinguishing value:** it must stay unique within the group.
- Other users see a collection grouped the same way when its owner has variants on.
- The feed, market and comments work per item, unchanged.

### Data

- `items.variant_group_id uuid NULL`, indexed.
  - Items share a group when the values are equal.
  - All items in a group are in the same collection.
  - When the first variant is made from an item without a group, that item's `variant_group_id` is set to its own
    `id`.
- `collections`:
  - `variants_enabled boolean NOT NULL DEFAULT false`;
  - `variant_key_attribute_id integer NULL REFERENCES attributes(id) ON DELETE SET NULL`;
  - `variant_varying_attribute_ids integer[] NOT NULL DEFAULT '{}'`.
- Domain:
  - `ItemProvided.VariantGroupId`;
  - `CollectionProvided.VariantsEnabled`, `VariantKeyAttributeId`, `VariantVaryingAttributeIds`.
  - A static `VariantRules` holds:
    - `SharedAttributeIds(typeAttributes, collection)`: all of the type's attributes minus the key, the varying ones
      and the catalogue reference;
    - `IsActive(collection)`: enabled and the key is set.

### API

- `PUT /api/Collections/{id}/VariantSettings`, owner only. Body:
  `{ "enabled": bool, "keyAttributeId": int?, "varyingAttributeIds": [int] }`. Validation:
  - When enabled, the key is required: `variantKeyRequired`.
  - The key must belong to the collection's type, must not be the catalogue reference, and its type must be String,
    Autocomplete, Select, Number or Date: `variantKeyInvalid`.
  - The varying IDs must belong to the type, exclude the key and the catalogue reference, and have no duplicates:
    `variantVaryingInvalid`.
  - Returns the updated collection. The generic collection PUT must **not** change these three fields; it keeps
    them.
- `AddPendingInput` gains `Guid? VariantOfItemId`.
  - With it, `Item` must be set and `MatchItemId` must be null; otherwise `chooseAMatchOrANewItem`.
  - The collection must have variants active (`variantsNotEnabled`).
  - The base item must be live and in the same collection (`matchItemNotFound`).
  - The backend **overwrites the shared attribute values with the base item's**.
  - The key value is required (`requiredAttributeMissing`, with the attribute name) and must be unique in the group,
    case-insensitive and trimmed (`variantAlreadyExists`).
  - It sets the group IDs, then continues as `AddAsNewAsync`, including saving the embedding.
- `PendingItemDto` gains `Variants: List<ItemProvided>`: every live item in the same group as any of `Similars`,
  excluding those already in `Similars`. The app groups `Similars` and `Variants` by `variantGroupId ?? id`.
- Item update (`PUT /api/Items/{id}`, and `Upsert` if it edits):
  - If the item has a group and the collection's variants are active, copy the shared attribute values to the other
    live items in the group, in the same transaction.
  - The key must stay unique in the group (`variantAlreadyExists`).
- Item list for a collection (the generic `api/Items/Page` used by My collection and other-user collections):
  - Optional query flag `groupVariants=true`, honoured only when the collection's variants are active.
  - After filtering, one row per group key (`variant_group_id ?? id`). The representative is the earliest
    `AcquiredAt`, ties broken by `Id`. A group is shown if any of its variants matches the filter.
  - Two `[NotMapped]` fields: `VariantCount` (live items in the group) and `VariantQuantity` (summed quantity).
  - Paging counts groups.
- `GET /api/Items/{id}/Variants`: the live items in the item's group, ordered by key value, then `AcquiredAt`.
  Readable by whoever can read the item.
- Deleting an item leaves its group alone. A group of one shows as a normal item (`VariantCount` 1: no badge).

### App

- **Collection edit form** (`collection_info_edit_form.tsx`), a new top section "Variants":
  - a switch "Group variants";
  - a select "Tells variants apart", listing the type's allowed attributes by their names;
  - checkboxes "Can differ between variants", for the remaining attributes;
  - an explanation line: "Turn this on if you collect items that look the same in a photo but differ in one detail,
    e.g. the text on the edge. When a photo matches one you have, Coffer asks which variant it is."
  - Save calls `VariantSettings` along with the existing update.
- **Review** (`app/review/index.tsx`, `components/review/*`):
  - Match chips are per group.
  - A new `variant_choice.tsx` lists the selected group's variants plus *Different {{attribute}}*.
  - A new-variant mode in `review_fields.tsx` shows shared fields read-only ("Same for all variants") and the key,
    varying, description and catalogue fields editable.
  - The action bar says **Add to this variant (+{{n}})** or **Add new variant**.
  - It sends `matchItemId` or `{ variantOfItemId, item }`.
- **Collection list**:
  - passes `groupVariants` from the local switch;
  - the card shows the **{{count}} variants** badge when `variantCount > 1`, and the quantity
    `×{{variantQuantity}}`.
- **Item details**:
  - a "Variants by {{attribute}}" list from `GET /api/Items/{id}/Variants`;
  - shared attributes marked "Same for all variants".
- Pure helpers in `utils/variants.ts`, tested with `node --test`:
  - `groupMatches(similars, variants)`;
  - `sharedAttributeIds(attributes, settings)`;
  - `variantChoices(group, keyAttributeId)`.
- All wording is general. The attribute names come from the type, e.g. "Different {{attribute}}" becomes
  "Different Skirt text". i18n in en and hu.

### Tests

- Backend:
  - Settings validation, including every error code.
  - The generic PUT leaves the settings alone.
  - Adding a variant: shared values copied over client values, key required, key unique, group IDs set on both
    items, the embedding is saved.
  - `Variants` in `PendingItemDto`.
  - Shared-attribute sync on edit.
  - `groupVariants` paging: representative, counts, filter matching any variant.
  - `GET Variants` permissions.
  - Variants off: today's behaviour, unchanged.
- App: the helpers, the i18n keys, tsc and lint.

---

## Out of scope (not now)

- A second photo of the skirt, and reading the skirt text with text recognition.
- Merging or splitting variants after the fact.
- Importing anything from crowncaps.info or any other catalogue.
- Per-type default variant settings set by the admin. The owner sets them per collection.

## Calls I made while writing this (the owner can overrule)

1. Variants are **separate items linked by a group ID**, not one item with child rows. This way the feed, market,
   comments, counts and AI matching keep working unchanged.
2. Shared-attribute values are **copied** onto each variant and kept in sync on edit, not stored once. The same
   reason applies.
3. The variant settings have their **own endpoint**, so the validation stays in one place.
4. Quantity, photo, description, private note, tags and the catalogue reference are **always per variant**.
5. A match without a recorded distinguishing value is listed as "{{attribute}} not recorded". The user can still pick
   it or add a different variant. There is no extra "fill it in first" step.
6. The grouped or separate view is a **device preference** per collection, not stored on the server.
7. New attributes go to the **end** of the order. The admin moves them.
