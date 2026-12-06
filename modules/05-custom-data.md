# Module 05: Custom data — metafields and metaobjects

> **Time:** about 5 hours · **You'll build:** the Branch Play metafield definitions and a `setup` metaobject, rendered on the sandbox product page · **Prerequisites:** Modules 2–4

## Why this matters
Every serious Shopify Plus build runs on custom data. Play styles, desk compatibility, fit ranges and curated setups aren't theme code; they're typed fields the merchandising team fills in, and the theme, filters, collections and Functions all read the same values. Get the definitions right and the category runs itself. Get them wrong (wrong type, no definition, a list where you needed a reference) and you find out months later when a filter or a collection rule can't use the field.

## Learning goals
- You can choose a metafield type for a job, including list, reference and `json` types, and explain the trade-offs.
- You can create metafield and metaobject definitions in the admin and with the Admin GraphQL API, with validations, pinning and storefront access.
- You can read every common type in Liquid: plain values, lists, references, `json` and rich text.
- You can connect a metafield to a section or block setting as a dynamic source.
- You can load data in bulk with the bulk editor, a product CSV, or `metafieldsSet` run from the Shopify CLI.

## Concepts

### Definitions first, always

A metafield is `namespace.key` on an owner (product, variant, collection, customer, order, shop…), plus a `type` and a `value`. A **definition** is the schema for it: name, type, validations and options. Without a definition a metafield is an untyped string the admin can't edit or validate.

- **Namespace:** `custom` is the merchant's default namespace, and what the admin uses when you create a definition there. Apps use `$app` (app-owned) or their own.
- **Key:** lower case, underscores. Changing it later means migrating data, so settle it now.

The types you'll use most:

| Type | Liquid `.value` | Branch Play field |
|---|---|---|
| `single_line_text_field` | string | `custom.tier` (good, better, best) |
| `list.single_line_text_field` | array of strings | `custom.play_style` |
| `number_integer`, `number_decimal` | number | discount percent |
| `boolean` | true/false | — |
| `product_reference` | a `product` object | — |
| `list.product_reference` | a list of `product` objects | `custom.fits_desks` |
| `metaobject_reference`, `list.metaobject_reference` | metaobject(s) | a product's setups |
| `json` | an object you can walk with dot notation | `custom.fit_ranges` |
| `rich_text_field` | structured rich text | care notes |

Not every type has a list version: `boolean`, `json`, `money`, `multi_line_text_field` and `rich_text_field` don't. Every reference type does.

**Validations** keep data clean at entry time: `choices` (up to 128 preset values for single-line text), `min` and `max` for numbers, `list.min` and `list.max` for list length, a `metaobject_definition_id` for metaobject references, and a JSON schema for `json`. **Pinning** a definition shows it on every product page in the admin. **Storefront access** controls the Storefront API (headless, Hydrogen); Liquid can read metafields whatever that setting says. **Capabilities** switch on extras per definition, such as "use as a smart collection condition" and "admin filterable".

**Gotcha:** the type decides what you can do later, not just what you can store. Smart collection conditions accept only true/false, integer, decimal, rating, single-line text (single or list) and metaobject reference fields. Search & Discovery filters accept single-line text (single or list), integer, decimal, true/false and metaobject reference (single or list). So `custom.fits_desks` as `list.product_reference` is perfect for "fits these desks" on a product page, but it **can't** be a collection rule or a storefront filter. Module 6 deals with that.

### Reading metafields in Liquid

Always go through `.value`. The metafield itself is an object with `type`, `list?` and `value`.

```liquid
{%- liquid
  assign styles = product.metafields.custom.play_style.value
  assign tier = product.metafields.custom.tier.value
  assign desks = product.metafields.custom.fits_desks.value
  assign fit = product.metafields.custom.fit_ranges.value
-%}

{%- if styles != blank -%}
  <ul class="badges">
    {%- for style in styles -%}
      <li>{{ style | replace: '-', ' ' | capitalize }}</li>
    {%- endfor -%}
  </ul>
{%- endif -%}

{%- if desks.count > 0 -%}
  <h2>Fits these desks</h2>
  <ul>
    {%- for desk in desks -%}
      <li><a href="{{ desk.url }}">{{ desk.title }}</a>, from {{ desk.price | money }}</li>
    {%- endfor -%}
  </ul>
{%- endif -%}

{%- if fit.seat_height_in -%}
  <p>Seat height {{ fit.seat_height_in[0] }}–{{ fit.seat_height_in[1] }} in</p>
{%- endif -%}
```

Three rules hide in that snippet:

1. **List length:** reference lists use `.count`; plain lists use `| size`.
2. **References resolve for you.** Each item in `fits_desks.value` is a full `product` object, with URL, price and images. No second lookup.
3. **`json` values are objects.** Walk them with dot notation or `['key']`, and index arrays with `[0]`.

For rich text, and for a quick default rendering of most types, use the `metafield_tag` filter: `{{ product.metafields.custom.care_notes | metafield_tag }}` outputs the rich text as HTML (a `<div class="metafield-rich_text_field">`). It also renders `list.single_line_text_field` as a `<ul>`, but not most other list types.

**Gotcha:** keys named `size`, `first` or `last` collide with Liquid filters. Use `product.metafields.custom['size']`.

Horizon reads metafields the same way: [blocks/review.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/review.liquid) reads the standard `reviews.rating` metafield's `.value.rating` and `.value.scale_max`, and [blocks/disclosures.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/disclosures.liquid) reads `closest.product.metafields.shopify.disclosure.value`.

### Dynamic sources: no code for the merchant

A section or block setting can be connected to a metafield in the theme editor (the "connect dynamic source" button next to a setting). The JSON template then stores a Liquid reference instead of a fixed value, like the `"{{ closest.collection.title }}"` you saw in Horizon's [templates/collection.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/templates/collection.json) in Module 1. Compatibility follows the setting type: `text`, `inline_richtext` and `richtext` settings accept single-line text (including lists), numbers and dates; `product_list` accepts `list.product_reference`; `metaobject` accepts a `metaobject_reference` of the same type. Theme blocks get the product through `closest.product`, which is why Horizon's blocks work on any product template.

This is the cheapest feature you'll ever ship: add a `text` block to the product template, connect it to `custom.tier`, done.

### Metaobjects: your own content types

A metafield adds a field to something that exists. A metaobject is a new thing with its own fields and entries: a "Setup" with a name, a list of products and a discount. The definition lives under **Settings → Custom data → Metaobjects**; entries are edited under **Content → Metaobjects**.

```
metaobject definition  "setup"            (the schema)
  fields: name · products (list.product_reference) · discount_percent (integer)
  entries:
    setup/competitive      → name "Competitive PC", 6 products, 5
    setup/couch-to-desk    → ...
```

Liquid reads them from the global `metaobjects` object by **type**, then **handle**:

```liquid
{%- assign setup = metaobjects.setup['competitive'] -%}
<h2>{{ setup.name.value }}</h2>
{%- for item in setup.products.value -%}
  <a href="{{ item.url }}">{{ item.title }}</a>
{%- endfor -%}

{%- for entry in metaobjects.setup.values -%}
  <a href="#{{ entry.system.handle }}">{{ entry.name.value }}</a>
{%- endfor -%}
```

Fields are read like metafields, with `.value`. System fields (`handle`, `id`, `type`, `url`) sit under `.system` so they can't collide with your field names.

**Gotcha:** older tutorials use `shop.metaobjects.setup.competitive`. That property has been replaced by the global `metaobjects`. Also, with the **publishable** capability on, draft entries return `nil` and are skipped in loops, so a missing setup is often just a draft.

There are two other ways in. A product can point at metaobjects through a `metaobject_reference` or `list.metaobject_reference` metafield (`product.metafields.custom.setups.value`). And a section can let the merchant pick an entry with a `metaobject` setting, which is usually the best of the three:

```json
{ "type": "metaobject", "id": "setup", "label": "Setup", "metaobject_type": "setup" }
```

**Metaobject web pages.** Turn on the web pages option on a definition (the `onlineStore` and `renderable` capabilities in the API) and every active entry gets its own URL under `/pages/<url-handle>/<entry-handle>`, rendered by `templates/metaobject/<type>.json`. Inside that template the entry is the `metaobject` object. Each Branch Play setup could have a shareable landing page this way, with SEO fields and a sitemap entry.

### Getting data in

| Route | Good for | Watch out for |
|---|---|---|
| Admin product page | One product, checking a definition works | Slow at scale |
| Bulk editor | Filling one field across 30 products, including references | Pick the metafield columns first |
| Product CSV | First import of a catalog | Only some types are supported (below) |
| Admin GraphQL | Repeatable scripts, migrations, metaobjects | Needs an authenticated app |

**Product CSV.** A metafield column header is `Name (product.metafields.namespace.key)`, for example `Tier (product.metafields.custom.tier)`; the plain `product.metafields.custom.tier` also works. List values are separated by semicolons, and references use global IDs: `gid://shopify/Product/123; gid://shopify/Product/456`. The Help Center's list of CSV-supported types (article "Using CSV files to import and export products", checked December 2026) includes `single_line_text_field`, `list.product_reference` and `list.metaobject_reference`, but not `list.single_line_text_field` or `json`. Plan to fill `play_style` and `fit_ranges` with the bulk editor or `metafieldsSet`. Variant metafields aren't in the product CSV at all.

**Admin GraphQL from the CLI.** Shopify CLI 5 can run Admin API operations against a store directly. Both commands run in Terminal.

Authenticate once, with the scopes you need. A browser window opens and asks you to approve the access; approve it, then come back to Terminal:

```bash
shopify store auth --store branch-play-demo.myshopify.com --scopes read_products,write_products,write_metaobject_definitions,write_metaobjects
```

Then run an operation saved in a file. Run this from the folder that contains `graphql/`:

```bash
shopify store execute --store branch-play-demo.myshopify.com --query-file graphql/create-play-style.graphql --allow-mutations
```

Mutations are refused unless you pass `--allow-mutations`, which is a sensible default. `shopify store graphiql --store …` opens a local GraphiQL to explore first. (Inside an app project, `shopify app execute` does the same with the app's credentials.)

The four mutations you need:

```graphql
# 1. A product metafield definition
mutation {
  metafieldDefinitionCreate(definition: {
    name: "Tier"
    namespace: "custom"
    key: "tier"
    type: "single_line_text_field"
    ownerType: PRODUCT
    pin: true
    validations: [{ name: "choices", value: "[\"good\",\"better\",\"best\"]" }]
    capabilities: { smartCollectionCondition: { enabled: true } }
  }) {
    createdDefinition { id }
    userErrors { field message code }
  }
}
```

```graphql
# 2. Values on a product (up to 25 per call; values are always strings)
mutation SetValues($metafields: [MetafieldsSetInput!]!) {
  metafieldsSet(metafields: $metafields) {
    metafields { namespace key value }
    userErrors { field message code }
  }
}
```

```json
{
  "metafields": [
    { "ownerId": "gid://shopify/Product/111", "namespace": "custom", "key": "play_style",
      "value": "[\"competitive-pc\",\"streaming\"]" },
    { "ownerId": "gid://shopify/Product/111", "namespace": "custom", "key": "fit_ranges",
      "value": "{\"seat_height_in\":[17,21],\"max_weight_lb\":300}" }
  ]
}
```

```graphql
# 3. The metaobject definition
mutation {
  metaobjectDefinitionCreate(definition: {
    type: "setup"
    name: "Setup"
    displayNameKey: "name"
    access: { storefront: PUBLIC_READ }
    capabilities: { publishable: { enabled: true } }
    fieldDefinitions: [
      { key: "name", name: "Name", type: "single_line_text_field", required: true }
      { key: "products", name: "Products", type: "list.product_reference" }
      { key: "discount_percent", name: "Discount percent", type: "number_integer",
        validations: [{ name: "min", value: "0" }, { name: "max", value: "50" }] }
    ]
  }) {
    metaobjectDefinition { id type }
    userErrors { field message code }
  }
}
```

```graphql
# 4. An entry
mutation {
  metaobjectCreate(metaobject: {
    type: "setup"
    handle: "competitive"
    capabilities: { publishable: { status: ACTIVE } }
    fields: [
      { key: "name", value: "Competitive PC" }
      { key: "products", value: "[\"gid://shopify/Product/111\",\"gid://shopify/Product/222\"]" }
      { key: "discount_percent", value: "5" }
    ]
  }) {
    metaobject { id handle }
    userErrors { field message code }
  }
}
```

**Gotcha:** a mutation that "worked" can still have failed. GraphQL returns HTTP 200 with the problem in `userErrors`. Always select `userErrors` and read it.

## Read
- [Custom data overview](https://shopify.dev/docs/apps/build/custom-data): when to use a metafield, a metaobject, or neither.
- [List of data types](https://shopify.dev/docs/apps/build/metafields/list-of-data-types): every type, which have list versions, and the value format for each.
- [List of validation options](https://shopify.dev/docs/apps/build/metafields/list-of-validation-options): `choices`, `min`/`max`, list length, JSON schema.
- [Liquid metafield object](https://shopify.dev/docs/api/liquid/objects/metafield): `.value` per type, lists, `json`, `.count` versus `size`.
- [Liquid metaobject object](https://shopify.dev/docs/api/liquid/objects/metaobject) and [metaobject_definition](https://shopify.dev/docs/api/liquid/objects/metaobject_definition): access by type and handle, `values`, the publishable note.
- [Dynamic sources](https://shopify.dev/docs/storefronts/themes/architecture/settings/dynamic-sources): which setting types accept which metafield types.
- [Manage metafield definitions](https://shopify.dev/docs/apps/build/metafields/definitions) and [About metaobjects](https://shopify.dev/docs/apps/build/metaobjects): the GraphQL and TOML routes, merchant-owned versus app-owned.
- [shopify store execute](https://shopify.dev/docs/api/shopify-cli/store/store-execute): every flag, including `--variable-file`.

## Watch
- [Shopify Liquid Tutorial - Metaobject and Metaobject List Theme Settings](https://www.youtube.com/watch?v=uhDXF92J2TE) — Stacking Context - Shopify Development Tutorials, Dec 2024, ~15 min. Shows the `metaobject` and `metaobject_list` settings end to end, including how the JSON template stores the choice (13:37).
- [Declarative custom data + new app dev = 🔥 | Editions.dev 2025](https://www.youtube.com/watch?v=iQzaT53-sRE) — ShopifyDevs, Jul 2025, ~13 min. The app-owned alternative: definitions in `shopify.app.toml`, deployed with the app. Watch it to know when you'd choose that over merchant-owned `custom` definitions.

## Exercises

Capstone values come from the [capstone catalog](../capstone.md#the-catalog). Create at least the Ergonomic Chair Pro, the Duo, Tria and L-Standing desks and the Monitor Arm as products if they don't exist yet (title and price are enough).

### Warm-up (15–30 min)
1. In **Settings → Custom data → Products**, create `custom.tier` (single-line text, preset choices good/better/best, pinned).
2. Set it to `best` on the chair.
3. Let the sandbox product section accept theme blocks (`{% content_for 'blocks' %}` plus `"blocks": [{ "type": "@theme" }]` in its schema, as in Module 3). In the theme editor, add Skeleton's `text` block to the product template and connect its Text setting to `custom.tier` as a dynamic source.

**Done when:** the chair page shows "best" and you changed nothing in Liquid to get it.

### Build (1–3 h)
1. Create the remaining definitions:
   - `custom.play_style`: list of single-line text, preset choices `competitive-pc`, `console`, `sim-racing`, `streaming`, `small-space`; pinned; usable as a smart collection condition.
   - `custom.fits_desks`: list of product references.
   - `custom.fit_ranges`: JSON, with a validation schema that requires `seat_height_in` as an array of two numbers.
2. Create the `setup` metaobject definition (name, products, discount percent 0–50, storefront access on, active/draft status on), either in the admin or with mutation 3 above via `shopify store execute`.
3. Create the **Competitive PC** setup entry (handle `competitive`, discount 5) with the products you have.
4. Fill data: play styles on the chair (`competitive-pc`, `console`, `sim-racing`, `streaming`), `fits_desks` on the monitor arm (Duo, Tria, L-Standing), and `fit_ranges` on the chair. Use the bulk editor for at least one field and `metafieldsSet` for at least one.
5. Create `snippets/branch-data.liquid` in the sandbox and render it from the product section. It prints play-style badges, the tier, the "fits these desks" list and the seat-height range, each only when the field has a value.
6. Create `sections/setup.liquid` with a `metaobject` setting (`metaobject_type: "setup"`) and a preset. It renders the setup name, its products with prices, the total, and the total after the discount.

<details><summary>Hint: totals</summary>
Prices in Liquid are in cents. Sum with <code>plus</code> in the loop, then <code>times: discount | divided_by: 100</code> for the saving, and pass the result through <code>money</code>. <code>setup.discount_percent.value</code> is already a number.
</details>

<details><summary>Hint: when nothing renders</summary>
Check in this order: is the entry Active (not Draft)? Is the setting actually set in the editor? Are you reading <code>.value</code>? Does <code>{{ product.metafields.custom.play_style.type }}</code> print the type you expect?
</details>

**Done when:**
- The chair page shows four play-style badges and the seat-height range; the monitor arm page lists three desks with links and prices.
- A product with no metafields shows none of these headings.
- The setup section, added on the home page in the theme editor, shows Competitive PC with its products, the total and the 5% price.
- `shopify theme check --path course-theme` reports no offenses.

### Stretch (optional)
1. Turn on web pages for the `setup` definition and create `templates/metaobject/setup.json` that uses your setup section. Make the section fall back to the template's `metaobject` when no setting is chosen.
2. Write `graphql/seed-setups.graphql` plus a variables file that creates all four setups from `products.ts` in one run of `shopify store execute --variable-file`.

**Done when:** `/pages/<url-handle>/competitive` renders the setup, and re-running your seed file reports a `userErrors` "taken" handle error instead of creating duplicates.

## Check yourself

<details><summary>When do you use a metaobject instead of a metafield?</summary>
When the thing has several fields of its own and is reused across products: a setup, a designer, a size chart. A metafield is a field on something that already exists.
</details>

<details><summary>Why make <code>fits_desks</code> a product reference list rather than a list of desk names?</summary>
References resolve to real products in Liquid (URL, price, image, availability) and can't drift when a desk is renamed. The trade-off: reference lists can't be smart collection conditions or Search & Discovery filters.
</details>

<details><summary>What does the "storefront access" setting on a metafield definition control?</summary>
Visibility in the Storefront API for headless storefronts. Liquid can read metafields regardless. Metaobjects need storefront access to show up as dynamic sources in the theme editor.
</details>

<details><summary>How do you get the number of items in a list metafield?</summary>
<code>.value.count</code> for reference lists, <code>.value | size</code> for plain lists.
</details>

<details><summary>Your <code>metafieldsSet</code> call returned 200 but nothing changed. What do you check?</summary>
<code>userErrors</code> in the response. Then the value format: values are strings, lists are JSON arrays inside that string, and references must be global IDs.
</details>

<details><summary>Why are `json` metafields risky for merchants, and how do you reduce the risk?</summary>
The admin shows a code editor, so it's easy to save the wrong shape. Add a JSON schema validation so bad shapes are rejected, and keep JSON for structured data the theme reads, not for copy merchants edit often.
</details>

## In the capstone
- **Stage 3, catalog data:** these are the real definitions. Create them once here, and the CSV import fills the rest. Expect to set `play_style` and `fit_ranges` outside the CSV.
- **Stage 5, setups section:** reads the `setup` metaobject exactly as in the Build step; the setup builder takes its default products from the same entries.
- **Stage 5, fit check:** reads `custom.fit_ranges` on each chair, so copy and logic come from one place.
- **Stage 6, bundle pricing:** the cart transform Function can read the setup's `discount_percent`, so changing a discount is a content edit, not a deploy.

## Proof for your portfolio
- [ ] Commit `snippets/branch-data.liquid`, `sections/setup.liquid` and your `graphql/` files.
- [ ] Screenshot **Settings → Custom data → Products** showing the five definitions and their types.
- [ ] Screenshot the chair page with badges and seat height, and the setup section with the discounted total.
- [ ] In PROGRESS.md, write which data you loaded by CSV, bulk editor and GraphQL, and one sentence on why `fits_desks` is a reference list.
