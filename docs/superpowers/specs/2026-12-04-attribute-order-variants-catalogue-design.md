# Attribute order, catalogue links, variants and checklists (+ help page and tutorial): design

Date: 2026-12-04, updated 2026-12-18 · Status: agreed with the owner in conversation, not yet implemented.

## Why

Feedback on the Reddit post (see `docs/reddit/replies.txt`):

- Cap collectors collect caps that look **identical from the front** but have a different **skirt text** (the print
  around the edge). The photo match can't tell them apart. So today Coffer would add +1 to the wrong entry.
- Collectors use **crowncaps.info**. It has no public API, and its terms forbid copying, scraping or bulk-downloading
  its data. The most Coffer can offer is a per-item **link to the item's catalogue page**, storing only the ID or link.
- Collectors want to group caps their own way. Examples: the same cap from different countries, or the same design
  with different skirt texts.
- Collectors want a **checklist**, e.g. "the Fanta caps I still need". Coffer isn't a catalogue, so checklists are
  built by hand from caps the community has registered.

Everything here must stay **general**: it must not be hard-wired to caps. A new item type gets the same features by
configuring it in the Manager. **The app must not need an update** when a type's configuration changes. All
type-specific words (attribute names, the catalogue name) come from the backend and Manager, inside general,
translated app sentences.

## The parts (implement in this order, one milestone commit each)

1. **Attribute order replaces the `Primary` flag.**
2. **A catalogue reference attribute on every item type.**
3. **Variants in a collection.** They are off by default and configured per collection by its owner, starting from a
   preset per item type.
4. **Checklists**, next to Follows.
5. *Future:* **Help page.** The header's "?" opens a searchable page describing every feature.
6. *Future:* **Tutorial.** A coach-mark walkthrough, shown on first start and available from Settings.
7. *Future:* **Verification and identification.** Users confirm other users' item details; an item becomes Verified
   at 5 votes. A photo mode then identifies unknown caps against verified ones and can prefill them into the review.
8. **The feed reaches older items.** There's no 7-day limit any more: older items appear less often, with occasional
   spikes. This part is small and independent and can be done at any time.

Parts 5, 6 and 7 are written to the same level of detail, so they can be implemented the same way later. Parts 3 and 4
already link to the help page where noted. Until part 5 exists, those links open the same explanation as a bottom
sheet.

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

### What a variant group is

A **variant group** is a set of items in one collection that the owner treats as "the same cap". The owner decides
what belongs together. It can be by look (identical fronts, different skirt text), by brand (Pepsi from different
countries, with different designs), or by anything else. Photos don't decide membership. A photo match is only one
way into a group.

Each variant is a separate item: its own photo (the review crop, as today), quantity, description, private note,
tags and catalogue reference. Items in a group share a `variant_group_id`. The feed, market, comments, counts and AI
matching keep working per item, unchanged.

### Off by default, but promoted

- Variants are **off** for every collection. When they are off, everything behaves exactly as today. Groups that
  already exist are kept, so turning variants back on restores them.
- Variants are one of Coffer's main features, so they are **visible, not hidden**:
  - The collection's edit page starts with a **Variants** section, styled as a highlighted card. It has the switch, a
    one-line summary and a **What are variants?** link.
  - **Every time** the user switches variants on, an **explanation sheet** opens before the change is saved. It shows
    a short text, a picture example and **Turn on** / **Cancel** buttons:
    - Title: "Variants: same cap, different details"
    - Text: "Some caps look the same in a photo but differ in a detail, like the text around the edge. Or you may
      want the same cap from different countries together. Variants keep them as one entry with separate counts.
      When a photo matches a cap you have, Coffer asks which variant it is."
    - Example: two cap pictures side by side, with labels such as "Skirt text: BRITVIC LTD" and "Skirt text: PEPSICO
      INC", and a grouped tile "2 variants" under them. The example pictures are bundled app assets: generic drawn
      caps, not real brands, in `assets/images/help/`.
  - The help page (part 5) has a **Variants** page with the same text and example. The **What are variants?** link
    opens it, and until part 5 exists it opens the explanation sheet without the switch buttons.

### Settings: Shared / Can differ / Tells apart

Each attribute of the collection's type has one role. The catalogue reference is excluded and always per variant.

- **Shared:** the same on every variant. It is copied when a variant is added and kept in sync on edit.
- **Can differ:** each variant has its own value, but it doesn't identify the variant (e.g. release year). It is
  optional when adding.
- **Tells apart:** each variant has its own value, and these values **identify** the variant. They label it in
  lists and are used for the duplicate warning. Any number of attributes can have this role, and at least one must
  when variants are on. When adding a variant, these values are **asked for but may be left empty**. An empty value
  shows as "{{attribute}} unknown", and the duplicate check treats empty as a value of its own.

**Presets.** The admin sets a default role for each attribute per item type in the Manager. For caps: Skirt text is
*Tells apart*, Release year (if it exists) is *Can differ*, everything else is *Shared*. Switching variants on copies
the type's preset into the collection.

The user sees one line, e.g. "Variants are told apart by: Skirt text". A **Customise…** button opens the full table,
with a three-way segmented control per attribute:

```
Name          (Shared)    Can differ    Tells apart
Country        Shared    (Can differ)   Tells apart
Skirt text     Shared     Can differ   (Tells apart)
Release year   Shared    (Can differ)   Tells apart
```

In the app, *Tells apart* is worded **Makes it a different variant**. The other two are **Same for all** and **Can
differ**.

### Three ways into a group

1. **Photo match, in review.** The user picks a match and the match expands to its group:
   - one row per variant, labelled with its tells-apart values in attribute order, e.g. "UK · BRITVIC LTD · 1998", with
     its count;
   - a last row **A new variant**.

   Picking a row adds +N to that variant. **A new variant** opens the new-variant form:
   - shared values are shown read-only, under "Same for all variants", copied from the match;
   - tells-apart and can-differ attributes, the description and the catalogue reference are editable.

   A match that is not in a group yet works the same way: a list of one, plus **A new variant**.
2. **No photo match, in review.** Next to **Add as new item** there is **Add as a variant of…**. It opens a search
   over the collection's items (by name and by tells-apart values). The user picks a base item, and the new-variant
   form follows as in 1. This is how a UK Pepsi with a different design joins the US Pepsi.
3. **By hand, on an item's page** (owner only, variants on):
   - **Group with…** opens the same search; the user picks one or more items to join this item's group.
     - If a joining item is in another group, that whole group joins.
     - Shared values: the values of **this** item (the one whose page is open) are copied onto the joining items.
       Before saving, a confirmation lists what changes, e.g. "Country changes from USA to UK on 2 items".
   - **Remove from group** takes the item out. A group left with one item is dissolved.

### Warnings instead of refusals

- **Duplicate.** All tells-apart values equal an existing variant in the group, compared trimmed and
  case-insensitively, with empty equal to empty. The user sees one question with two buttons:
  - "You already have *UK · BRITVIC LTD*. Add to that one?"
  - **Add to that one**: +N on the existing variant.
  - **Keep as separate variant**: adds it anyway.

  The same check runs when a tells-apart value is edited on the item page, with buttons **Save anyway** and
  **Cancel**.
- **Editing a shared value** shows a note on the edit form under each shared field: "Shared: this changes all
  {{count}} variants".

### Display

- **Collection list** (variants on):
  - one tile per group, showing the earliest-acquired variant's photo and name;
  - the badge **{{count}} variants** and the total quantity;
  - a strip of up to three small photos of the other variants at the bottom of the tile, because variants may look
    different.
  - A **Grouped / Show separately** switch, kept per collection on the device; the default is Grouped.
- **Item page**:
  - a **Variants** section headed "Variants by {{attributes}}" (the tells-apart names joined with " · "), one row per
    variant: thumbnail, label, count; tapping opens it;
  - shared attributes marked "Same for all variants";
  - the owner's actions **Group with…** and **Remove from group**.
- Other users see the collection grouped the same way when its owner has variants on.

### Data

- `items.variant_group_id uuid NULL`, indexed.
  - All items in a group are in the same collection.
  - When the first variant is made from an item without a group, that item's group ID is set to its own `id`.
- `collections`:
  - `variants_enabled boolean NOT NULL DEFAULT false`;
  - `variant_key_attribute_ids integer[] NOT NULL DEFAULT '{}'`, the tells-apart attributes;
  - `variant_varying_attribute_ids integer[] NOT NULL DEFAULT '{}'`, the can-differ attributes.
- `collection_types`: `variant_preset_key_attribute_ids integer[] NOT NULL DEFAULT '{}'` and
  `variant_preset_varying_attribute_ids integer[] NOT NULL DEFAULT '{}'`. The migration sets the caps preset by
  looking up the attribute names.
- Validation for both the collection settings and the preset:
  - IDs belong to the type and aren't the catalogue reference;
  - the two lists don't overlap and have no duplicates;
  - the tells-apart type is String, Autocomplete, Select, Number or Date.

  Errors: `variantKeyInvalid`, `variantVaryingInvalid`. When variants are enabled, at least one tells-apart attribute
  is required: `variantKeyRequired`.
- Deleting an attribute removes its ID from these arrays, in the same transaction as the delete.
- Domain: a static `VariantRules` with
  - `IsActive(collection)`: enabled and at least one key;
  - `SharedAttributeIds(typeAttributes, collection)`;
  - `Label(item, keyAttributes)`;
  - `SameKey(a, b, keyAttributes)`.

### API

- `PUT /api/Collections/{id}/VariantSettings`, owner only. Body:
  `{ "enabled": bool, "keyAttributeIds": [int], "varyingAttributeIds": [int] }`. It returns the collection. The
  generic collection PUT keeps these fields unchanged.
- Manager: `ItemTypeInput` gains `VariantPresetKeyAttributeIds` and `VariantPresetVaryingAttributeIds`. The public
  collection type JSON gains `variantPreset: { keyAttributeIds, varyingAttributeIds }`.
- `AddPendingInput` gains `Guid? VariantOfItemId` and `bool KeepDuplicate`.
  - With `VariantOfItemId`, `Item` must be set and `MatchItemId` must be null.
  - Variants must be active: `variantsNotEnabled`.
  - The base item must be live and in the collection: `matchItemNotFound`.
  - The backend **overwrites shared values with the base item's**.
  - If the tells-apart values equal an existing variant and `KeepDuplicate` is false, it returns 409
    `variantAlreadyExists` with `{ existingItemId }` in the error arguments. The app then shows the warning and
    re-sends with `MatchItemId = existingItemId` or with `KeepDuplicate = true`.
  - Otherwise it sets the group IDs and continues as `AddAsNewAsync`, including saving the embedding.
- `PendingItemDto` gains `Variants: List<ItemProvided>`: every live item in the same group as any of `Similars`,
  excluding those already in `Similars`. The app groups by `variantGroupId ?? id`.
- `POST /api/Items/{id}/Group`, body `{ "itemIds": [Guid] }`, owner only, variants active, same collection. Rules as
  in "Three ways into a group", point 3.
  - The confirmation data comes from `POST /api/Items/{id}/Group/Preview`, same body. It returns the list of changes
    `[{ itemId, attributeId, from, to }]`.
- `DELETE /api/Items/{id}/Group`: leave the group. A group left with one item is dissolved.
- `GET /api/Items/{id}/Variants`: the live items in the item's group, ordered by label, then `AcquiredAt`. Readable
  by whoever can read the item.
- Item update (`PUT /api/Items/{id}`):
  - in a group with variants active, shared values are copied to the other live items in the group, in the same
    transaction;
  - a tells-apart duplicate returns 409 `variantAlreadyExists` unless `?keepDuplicate=true`.
- Item list (`api/Items/Page`), optional `groupVariants=true`, honoured only when variants are active:
  - one row per group key (`variant_group_id ?? id`). The representative is the earliest `AcquiredAt`, ties broken
    by `Id`.
  - A group is shown if any variant matches the filter. Paging counts groups.
  - `[NotMapped]` fields: `VariantCount`, `VariantQuantity`, and `VariantPreviewImages` (up to 3 file names of other
    variants).

### App

- Collection edit form (`collection_info_edit_form.tsx`): the top Variants card (switch, summary, **Customise…**,
  **What are variants?**). The explanation sheet opens on every switch-on. It is a new component,
  `components/variants/variants_explainer.tsx`, reused by the help page.
- Review (`app/review/index.tsx`, `components/review/*`):
  - match chips per group;
  - a new `variant_choice.tsx`;
  - **Add as a variant of…**, using a new `components/variants/item_picker.tsx` (collection item search);
  - a new-variant mode in `review_fields.tsx`;
  - a duplicate warning dialog using the existing `confirm_dialog.tsx`;
  - action bar labels **Add to this variant (+{{n}})**, **Add new variant**, **Add as a variant of…**.
- Collection list: passes `groupVariants`; the tile badge and photo strip.
- Item page: the Variants section, **Group with…** (picker plus preview confirmation), **Remove from group**, and the
  shared-field notes in the edit form.
- Pure helpers in `utils/variants.ts`, tested with `node --test`:
  - `groupMatches`, `variantLabel`, `sameKey`, `sharedAttributeIds`, `applyPreset`.
- All wording is general. Attribute names come from the type. i18n in en and hu.

### Tests

- Backend:
  - settings and preset validation, every error code;
  - the generic PUT leaves the settings alone;
  - adding a variant from a match and from no match: shared values overwritten, the 409 duplicate flow, the
    `KeepDuplicate` path, group IDs set, embedding saved;
  - empty tells-apart values;
  - `PendingItemDto.Variants`;
  - Group and Preview: merging groups, shared values copied from the target, the change list;
  - leaving a group, and dissolving a group of one;
  - shared sync on edit, and the edit duplicate 409;
  - `groupVariants` paging, counts and preview images;
  - `GET Variants` permissions;
  - attribute delete cleans the arrays;
  - variants off: today's behaviour unchanged.
- Manager: the preset editor round-trips.
- App: the helpers, the i18n keys, tsc and lint.

---

## Part 4: Checklists

### What it is

A **checklist** is a user's own list of caps to look out for, e.g. "Fanta caps" or "Cola". Entries are caps that
**other collectors registered** in Coffer. The user ticks an entry **by hand** when they have it. Nothing is ticked
automatically.

- Checklists are **private**: only their owner sees them.
- A checklist belongs to **one item type**, because entries need the type's attributes.
- Limits: 50 checklists per user, 1000 entries per checklist (`checklistLimitReached`, `checklistFull`).

### Where it lives

The **My Follows** tab gets a segmented control at the top: **Collections | Checklists**.

- *Collections* is today's list.
- *Checklists* lists the user's checklists, grouped by item type like follows. Each row shows the name and the
  progress, e.g. "12 of 30". There is a **New checklist** button, which asks for the name, item type and an optional
  description.
- Tapping a checklist opens `app/checklist/[id].tsx`.

### Adding entries

- **One at a time:** an **Add to checklist** action on any other user's item page, including items opened from the
  feed, search or someone's collection. It opens a sheet listing the user's checklists of the item's type, plus
  **New checklist…**.
- **A whole variant group in one click:** when the item is in a variant group and its owner has variants on, the same
  sheet offers **Add all {{count}} variants**. Every variant becomes its own entry.
- Duplicates are skipped silently: the same source item is never added twice to the same checklist. The result
  message says "Added {{added}}, {{skipped}} already on the list".
- The user's own items can't be added. They already have them.

### What an entry is (a snapshot)

An entry stores a **snapshot** taken when it is added:
- a copy of the source item's photo (in `AppPaths.Images/checklists`);
- its attribute values;
- its group label (the tells-apart values under the source collection's settings).

It also keeps a link to the source item and its collection. The checklist stays stable when the source owner edits
their item.

- If the source item is deleted, removed by moderation, or its owner deletes their account, the entry's **photo copy
  is deleted** and replaced by a placeholder, and the link is cleared. The text details stay, and the entry shows
  "The original was removed".
- Fields:
  - `have` (bool, the manual tick) and `have_at`;
  - a free-text `note`, e.g. "seen at the Vienna flea market".

### Highlighted details, sorting and filtering

- Each checklist has **highlighted attributes**, shown as chips on every entry.
  - Default: the tells-apart attributes of the user's first collection of that type with variants on, otherwise the
    type's variant preset tells-apart attributes, otherwise the name attribute only.
  - The user changes them in the checklist's settings (multi-select of the type's attributes).
- **Sort**:
  - by any of the type's attributes (highlighted ones listed first);
  - by date added;
  - needed first / have first.
- **Filter**:
  - **Still needed** / **Have** / **All**;
  - plus the highlighted attributes' values, e.g. Country = UK. The value lists are built from the entries.
- Sorting and filtering happen **in the app**: a checklist loads whole (at most 1000 entries). The sort and filter
  choices are kept per checklist on the device.
- The entry row shows the photo, name, highlighted chips, the tick box (labelled "Have it" for screen readers) and the
  source ("from {{collection}} by {{user}}"). Tapping an entry opens the source item if it still exists, otherwise the
  snapshot view.

### Data

- `checklists`: `id uuid`, `user_id`, `collection_type_id`, `name` (1–60 characters), `description` (≤500),
  `highlighted_attribute_ids integer[]`, `created_at`, `updated_at`.
- `checklist_entries`:
  - `id uuid`, `checklist_id`, `source_item_id uuid NULL` (the link), `source_collection_id uuid NULL`;
  - `image text NULL`;
  - `attributes jsonb`: `[{ attributeId, valueString, valueNumber, valueDate, valueBoolean }]`;
  - `label text NULL`, `have boolean NOT NULL DEFAULT false`, `have_at`, `note` (≤300), `added_at`;
  - unique `(checklist_id, source_item_id)` where the source isn't null.
- Deleting a checklist deletes its entries and photo copies. Account deletion deletes the user's checklists.
- The clean-up hooks for a source going away (photo copy removed, link cleared) go into the existing item-delete,
  moderation-removal and account-deletion paths.

### API (owner only throughout)

- `GET /api/Checklists`: the list with progress counts.
- `POST /api/Checklists`: create.
- `PUT /api/Checklists/{id}`: name, description, highlighted attributes.
- `DELETE /api/Checklists/{id}`.
- `GET /api/Checklists/{id}`: the checklist and all its entries.
- `POST /api/Checklists/{id}/Entries`, body `{ "itemIds": [Guid] }`:
  - one ID, or a group's IDs (the app gets them from `GET /api/Items/{id}/Variants`);
  - the items must be readable, of the checklist's type and not the user's own;
  - returns `{ added, skipped }`.
- `PATCH /api/Checklists/{id}/Entries/{entryId}`, body `{ have?, note? }`.
- `DELETE /api/Checklists/{id}/Entries/{entryId}`.
- `GET /api/Checklists/Image/{file}`: the photo copy, owner only.
- Errors: `checklistNotFound`, `checklistLimitReached`, `checklistFull`, `checklistWrongType`,
  `checklistOwnItem`, plus field validation codes.

### Tests

- Backend:
  - CRUD and ownership (others get 404);
  - add one and add a group; skipped duplicates; type mismatch; own item; limits;
  - snapshot contents;
  - the source-gone clean-up for delete, moderation and account deletion;
  - tick and untick, and the note.
- App:
  - pure helpers in `utils/checklist.ts` (sort, filter, value lists, default highlighted attributes), tested with
    `node --test`;
  - i18n keys, tsc and lint.

---

## Part 5 (future): Help page

### What it is

The **?** icon in the header opens a **Help** page. Today it is a stub that only logs "Help Pressed", in
`components/collections/tabs/layout/collection_tabs_custom_layout.tsx:29`. The help page explains what Coffer is and
every feature, briefly and clearly, with example pictures where they help.

### Layout

- Route `app/help/index.tsx`:
  - the header "Help";
  - a **search field** at the top;
  - under it, **sections** of descriptive menu items, each with an icon, a title and a one-line subtitle.
    - **Getting started**:
      - "What is Coffer?"
      - "Your first collection"
      - "Adding caps with photos"
    - **Your collection**:
      - "Reviewing found caps"
      - "Duplicates and counts"
      - "Variants"
      - "Catalogue links"
      - "Editing and deleting items"
    - **Community**:
      - "The home feed"
      - "Following collections"
      - "Checklists"
      - "Reactions and comments"
      - "News, stats and Shape What's Next"
    - **Market**:
      - "Selling and swapping"
      - "Searching for a cap"
      - "Chats and deals"
      - "Meeting up and the handoff QR code"
      - "Trading safely"
    - **Your account**:
      - "Profile and sign-in"
      - "Language"
      - "Reports and moderation"
      - "My activity"
      - "Tutorial" (this item restarts the tutorial; see part 6)
- Route `app/help/[topic].tsx`, one page per topic:
  - the title;
  - 2–5 short paragraphs or a short numbered list ("How to…");
  - optional example pictures with captions;
  - an optional **Try it** button that navigates to the feature's screen;
  - **Related** links to other topics.
- **Search** matches the topic titles, subtitles, keywords and body text, in the app's current language. It is
  client-side, and the results list highlights the matched title.

### Content

- Bundled with the app, so it works offline and is translated:
  - text in a new i18n namespace `help` (en, hu);
  - each topic declared in `src/const/help_topics.ts` as
    `{ id, section, icon, titleKey, subtitleKey, bodyKeys[], keywordsKey, images?: [{ asset, captionKey }],
    tryIt?: route, related?: id[] }`;
  - pictures in `assets/images/help/`: cropped app screenshots, or drawn examples like the variants example.
- Type-specific names (catalogue name, attribute names) are inserted at run time from the item types, so the text stays
  general.
- **Deep links:** any screen can open a topic with `router.push("/help/variants")`. The **What are variants?** link
  (part 3) and the tutorial's final step (part 6) use this.

### Tests

- `node --test`:
  - every topic has its i18n keys in en and hu;
  - every `related` ID exists;
  - every image asset exists;
  - the search helper (`utils/help_search.ts`) ranks a title match above a body match.

---

## Part 6 (future): Tutorial

### What it is

A typical phone **coach-mark tutorial**. It isn't interactive: the user can only read and move between steps.

- A **dark, see-through overlay**, `rgba(0,0,0,0.7)`, covers the screen. It has a **cut-out highlight** (rounded
  rectangle, with a thin gold outline) around the button or section the step is about.
- A **tooltip card** next to the highlight has:
  - the title;
  - 1–2 short sentences: what it is and what you can do with it;
  - the step counter, e.g. "2 of 5";
  - **Previous** and **Next**, and **Skip** at the top.
- Taps outside the buttons do nothing.

### When it shows

- **On first start**, after the first sign-in on the device, if it isn't completed.
- **From Settings:** a new row **Tutorial – Show how Coffer works**, and from the help page's "Tutorial" item.
- It is **marked completed** when the user presses **Skip**, or finishes the last step. The flag is stored locally per
  user ID in AsyncStorage (`asyncstoragekeys.tutorialDone`). Starting it from Settings always works, whatever the flag
  says.

### Steps (5 main steps, up to 3 sub-steps each, then a final step)

The tutorial switches tabs itself between main steps. It doesn't open other screens.

1. **Home**
   - 1a. The feed: "Fresh finds from other collectors. Collections you follow come first."
   - 1b. The search field: "Search collectors, caps and #tags."
   - 1c. The **+** button: "Add caps with a photo. Coffer checks them against your collection, so duplicates are
     counted, not added twice."
2. **Collections**
   - 2a. The collection list: "Your collections, one per item type or theme."
   - 2b. The waiting-for-review banner, or the list itself if there is no banner: "Caps found on your photos wait here
     until you review them."
3. **My Follows**
   - 3a. The Collections segment: "Collections you follow. Their new caps show up in your feed."
   - 3b. The Checklists segment: "Lists of caps you're looking for. Tick them off as you get them."
4. **Community**
   - 4a. The three cards: "News, community stats, and Shape What's Next, where you vote on the next item type."
5. **Market**
   - 5a. **Sell / Swap** and **I'm searching**: "List caps to sell or swap, or post what you're looking for."
   - 5b. The tabs: "Chats and deals with other collectors."
6. **Final:** highlights the header's **?** icon. "That's the basics. You'll find everything else in Help." It has the
   buttons **Open Help** and **Done**; both mark the tutorial completed.

### Implementation

- `components/tutorial/tutorial_provider.tsx`: context with `start()`, the current step, and a registry of targets.
- `useTutorialTarget(id)` returns a ref callback. A component registers its element under an ID such as
  `"home.search"`. The provider measures it with `measureInWindow` when the step shows.
- The steps are declared in `src/const/tutorial_steps.ts` as
  `{ id, tab, targetId, titleKey, textKey, sub?: [...] }`. Text goes in the i18n namespace `tutorial` (en, hu).
- **A missing target** (e.g. no review banner) shows the card centred, without a cut-out, with the step's fallback
  text.
- The cut-out is drawn with four overlay rectangles around the target. This needs no new native module.
- Accessibility:
  - the card is announced as a dialog and focus moves to its title;
  - **Previous**, **Next** and **Skip** are real buttons with labels;
  - reduced motion turns off the highlight's slide animation.

### Tests

- `node --test` for:
  - the step list (every step has i18n keys in en and hu, at most 6 main steps, at most 3 sub-steps);
  - the pure step navigation helper (`utils/tutorial_nav.ts`: next, previous, skip, completion).

---

## Part 7 (future): Verification and identification

Two connected features. **Verification** lets the community confirm that an item's details are correct.
**Identification** uses verified items to tell users what their unknown caps are. They're general: they work for any
published item type, not only caps.

### 7a. Verification

#### Behaviour

- On another user's item page there's a **Verify** button, worded in the app as **"These details are correct"**.
  Pressing it means: the details this user gave (name, country, etc.) are right.
- When **5 different users** have verified an item, it becomes **Verified**. The number lives in backend config as
  `VERIFY_THRESHOLD`, default 5.
- **What users see:**
  - Verified items show a **Verified** badge (a check-seal icon plus the word, not colour alone) on the item page,
    feed cards and collection tiles.
  - The item page shows its verifications: the count and who verified it, e.g. "Verified by 3 collectors", with their
    names. It shows **no progress towards the threshold** (no "2 of 5"). The threshold only works in the background.
- **Who can verify:**
  - signed-in users who aren't the owner, aren't suspended, and own at least one collection of the same item type.
    The last rule means people who collect that type, and it makes throwaway votes harder.
  - One vote per user per item. A user can withdraw their vote (**Undo verification**).
- **Votes are final.**
  - When users verify an item, that's it: the owner editing the item doesn't reset them.
  - There is no "wrong details" report reason, and no moderator action to remove a verification.
  - The status only drops if votes are withdrawn below the threshold.
- **Notifications** (in-app, if the notification feature covers it): "Your {{item}} is now verified".
- Only items in published types can be verified. A deleted item takes its votes with it.

#### Data and API

- Table `item_verifications`: `item_id`, `user_id`, `created_at`, primary key `(item_id, user_id)`.
- `items.verified_at timestamptz NULL`: set when the vote count reaches the threshold, cleared only if withdrawals
  take it below.
- `ItemProvided` gains `[NotMapped]` fields `VerificationCount`, `IsVerified` and `VerifiedByMe`, filled in by the
  item, feed and list queries.
- Endpoints:
  - `POST /api/Items/{id}/Verify` and `DELETE /api/Items/{id}/Verify`;
  - `GET /api/Items/{id}/Verifications`, the voters' public profiles.
- Errors: `cannotVerifyOwnItem`, `verifyNeedsCollectionOfType`. A repeat vote is idempotent and returns 200.
- **AI side:** each item's embedding metadata gains `collection_type_id` and `verified` (bool).
  - It is set when the embedding is saved.
  - The FastAPI service gets `POST /set_verified/{item_id}` with body `{ "verified": bool }` to update it, called
    whenever `verified_at` changes.
  - The migration backfills `collection_type_id` on all stored embeddings (the reembed tooling can do it) and sets
    `verified` to false.

### 7b. Identification

#### Behaviour

- The add-photo screen gets a mode switch at the top: **Add to collection | Identify**.
- In **Identify** mode the user:
  - picks the **item type** (not a collection), because nothing is added yet;
  - then takes photos or picks them from the gallery, exactly as when adding. **Several caps per photo** are fine.
- Every detected cap is compared **only against verified items** of that type, from every collection, with the
  type's model and its existing thresholds:
  - **Identified:** the best match reaches the type's `found` threshold, the same confidence the duplicate check
    uses.
  - **Possible matches:** none reaches `found`, but some reach `similar`. The top 3 are shown as "Could be one of
    these".
  - **Not identified:** "No verified match yet. Verified caps grow as the community verifies more."
- The **results screen** opens with a summary line, e.g. "4 caps found · 3 identified · 1 not identified". It has one
  card per cap:
  - the user's crop beside the verified item's photo, the **Verified** badge and **"Identified as {{name}}"**;
  - **all of the item's details**, in attribute order, including the catalogue reference as an **Open** button;
  - where it came from: "from {{collection}} by {{user}}".
  - If the identified item is in a **variant group**, it is shown **first**. Under it, **"…or one of these
    {{count}} variants"** lists the group's other variants, verified ones marked. The user can tap another variant to
    choose it instead; the card then shows that one's details.
- Two buttons at the bottom:
  - **OK** closes. Nothing is saved, and the crops are deleted.
  - **Add to my collection** asks which collection of that type, then puts the caps into that collection's **review
    queue**. Each one is prefilled with the chosen verified item's details: every attribute, including the catalogue
    reference. In review:
    - the user keeps or overwrites any value and fills in personal ones (description, private note, tags);
    - the **duplicate check against their own collection still runs**, so a cap they already have is offered as +1;
    - with variants on, the usual variant question applies;
    - unidentified caps join the queue empty, as they would today.

#### Data and API

- Backend:
  - `POST /api/Identify/{collectionTypeId}`, multipart photos. It calls the AI service and returns
    `{ identificationId, caps: [{ cropId, state: "identified" | "possible" | "none", matchItemId?, possibleItemIds[],
    variants[] }] }`, with the matched and possible items and their variant groups included.
  - Crops are kept in `AppPaths.Images/identify/{identificationId}/` for at most 24 hours. An hourly sweep deletes
    old ones, like the pending sweep.
  - `POST /api/Identify/{identificationId}/Add`, body `{ collectionId, choices: [{ cropId, itemId? }] }`. It turns the
    crops into pending items of that collection. Each carries `prefill_item_id`, the chosen verified item.
  - `DELETE /api/Identify/{identificationId}` is called on **OK**.
- `pending_items` gains `prefill_item_id uuid NULL`. The review loads that item's attribute values as the draft's
  starting values. It is a copy, made at review time; the verified item isn't linked to the new item afterwards.
- AI service: `POST /identify/{collection_type_id}`. It is the same pipeline as `image_check`, but the vector query
  filters on `collection_type_id = {id}` and `verified = true` instead of `collection_id`. It returns per cap the top
  matches with similarity, plus the state worked out from the type's `found` and `similar` thresholds. It also saves
  each crop's embedding as a `.npy` beside the crop, so **Add** can create pending items without detecting again.
- The help page (part 5) gets topics **"Verifying details"** and **"Identifying a cap"**. The tutorial is unchanged.

### Tests

- Backend:
  - verify and unverify; the threshold reached and lost;
  - each refusal rule;
  - an owner's edit keeps the votes and the status;
  - the `set_verified` call on every status change (fake AI client);
  - identify response mapping, including variant groups;
  - Add creates prefilled pending items;
  - the 24-hour sweep;
  - **OK** deletes the crops.
- AI service:
  - `/identify` filters to verified items of the type;
  - states at the threshold boundaries;
  - `set_verified` updates the metadata.
- App: pure helpers for the summary line and choosing a variant on a result card; i18n keys, tsc and lint.

---

## Part 8: Feed reaches older items

Small and independent of the other parts; it can be done at any time.

### Why

Today the feed only shows items acquired in the **last 7 days**
(`ItemsRepository.GetFeedPageAsync`: `AcquiredAt >= now - 7 days`, score = follow 100 + same country 50, then
newest). Items added earlier never come back. Users who posted their caps a while ago get no more likes, rarity
scores or verifications.

### Behaviour

- **No age limit.** The feed pages on for as long as the user scrolls (it is already paginated) and can show items of
  any age, even years old.
- **Newer is more common, older gets rarer.** The older an item is, the lower it ranks on average. The first pages
  are mostly recent finds, and older ones appear more and more sparsely as the user scrolls.
- **Spikes.** On each refresh a small, changing share of older items (about 3%) gets a boost and shows up among the
  recent ones. Earlier posts get seen again, liked, rated for rarity, or verified (part 7).
- **Follows and country still count.** Followed collections and same-country collectors keep their boost.
- **Stable while scrolling, fresh on refresh.** One scroll session has a fixed order, so pages never repeat or skip
  items. Pull-to-refresh (or opening the app) gives a new mix.
- The header banner ("Explore community finds! {{count}} recent posts") keeps meaning *recent*. It counts the last 7
  days from a new `recentCount`, not the feed's total, which is now every item.

### Ranking

`score = follow + country + recency + spike + jitter`, then `AcquiredAt` descending, then `Id`:

| Part | Points |
|---|---|
| follow | 100 if the user follows the item's collection |
| country | 50 if the owner's country is the user's country |
| recency | age ≤ 1 day: 80 · ≤ 7 days: 60 · ≤ 30 days: 40 · ≤ 90 days: 25 · ≤ 365 days: 10 · older: 0 |
| spike | 70 if the item is older than 30 days and `(feed_key + seed) % 100 < 3` |
| jitter | `(feed_key * 7 + seed) % 15`, i.e. 0–14, which mixes items of similar score |

- `feed_key` is a new `items.feed_key integer NOT NULL`, a random number 0–9999.
  - It is set when an item is created (`Random.Shared.Next(10000)`).
  - The migration backfills it with `floor(random() * 10000)::int`.
  - It is only used for this mixing.
- `seed` is a number 0–9999 that the app picks at random on app start and on every pull-to-refresh. It is sent with
  every page as `?seed=`. If it's missing (older app versions), it is 0.
- All of it is plain integer arithmetic and `CASE`-style conditions, so EF translates it on both PostgreSQL and the
  SQLite test database. No raw SQL.
- The weights live in one place, a static `FeedRanking` class, so they are easy to tune.

### Changes

- `ItemsRepository.GetFeedPageAsync(User, filter, page, pageSize, seed)`: drop the 7-day `Where` and use the score
  above.
- `FeedController`: read `seed`, and add `recentCount` to the response. Either `PagedList<Feed>` gets a
  `RecentCount`, or a wrapper is used; keep the app's existing paging hook working.
- App:
  - the feed query keeps a `seed` in its state, made on mount and on refresh, and sends it with every page;
  - the banner uses `recentCount`.
- Index `items(acquired_at)` if it doesn't exist. The query now scores every live item of published types. That is
  fine at the current scale; revisit if the item count grows a lot.

### Tests

- Backend:
  - items older than 7 days appear;
  - with a fixed seed, pages don't overlap and are stable across calls;
  - a different seed changes the order;
  - a spiked old item ranks among recent ones;
  - follow and country boosts are kept;
  - `recentCount` counts only the last 7 days;
  - a missing seed means 0.
- App: the seed is renewed on refresh and kept between pages (pure helper or hook test).

---

## Out of scope (not now)

- Photos of the skirt, and reading text from photos.
- Importing anything from crowncaps.info or any other catalogue.
- Ticking checklist entries automatically from photos or from the user's collection. The owner chose manual.
- Sharing checklists with other users, or public checklists.
- Checklist entries that don't come from a registered cap (typed by hand).
- Suggesting a variant group from a matching name ("You have Pepsi already. Add as a variant?"). Possibly later.

## Calls I made while writing this (the owner can overrule)

1. Variants are **separate items linked by a group ID**, not one item with child rows. This way the feed, market,
   comments, counts and AI matching keep working unchanged.
2. Shared values are **copied** onto each variant and kept in sync on edit, not stored once. The same reason applies.
3. The variant settings have their **own endpoint**, so the validation stays in one place.
4. Quantity, photo, description, private note, tags and the catalogue reference are **always per variant**.
5. Tells-apart values may be **left empty**, shown as "unknown". Release years are often not known.
6. Duplicates are a **warning with two choices**, not an error.
7. When grouping by hand, the **open item's shared values win**, and a preview lists every change first.
8. The grouped or separate view, and checklist sort and filter choices, are **device preferences**.
9. New attributes go to the **end** of the order; the admin moves them.
10. Checklist entries are **snapshots** with a link to the source. When the source goes away, the photo copy is
    deleted (it is someone else's photo) and the text stays.
11. Checklists are **private** and per item type.
12. Help content is **bundled in the app** (offline, translated), not served by the backend.
13. The tutorial's completed flag is **local per device and user**, not stored on the server.
14. Verifying needs a **collection of the same item type**. It makes throwaway votes harder. (Votes are final,
    with no reset and no moderation of verifications, as the owner decided.)
15. A voter can **withdraw** their vote. The status drops only if withdrawals take it below the threshold.
16. Identification compares **only against verified items**, from every collection, using the type's existing
    `found` and `similar` thresholds.
17. **Add to my collection** from identification goes **through the review queue**, prefilled, so the duplicate check
    against the user's own collection and the variant question still apply.
18. Feed mixing uses a **stored random `feed_key` per item plus a per-refresh seed** from the app. Integer arithmetic
    keeps paging stable within a scroll, gives a new mix on refresh, and works on SQLite tests without raw SQL.
19. The feed banner keeps counting the **last 7 days** (`recentCount`), since the feed total is now every item.
