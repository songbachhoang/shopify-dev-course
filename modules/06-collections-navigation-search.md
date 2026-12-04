# Module 06: Collections, navigation, search and filtering

> **Time:** about 5 hours · **You'll build:** rule-based gaming collections, a filter sidebar from `collection.filters`, and a two-level Gaming mega menu in the sandbox · **Prerequisites:** Modules 4 and 5

## Why this matters
This is how customers find things, and on a Plus brand it's where merchandising and code meet most often. Collections built from rules, filters fed by metafields and menus that deep-link into filtered views mean the merchandising team can launch a category or a play-style landing page without a developer. Your job is to know which parts are admin configuration, which are theme code, and the limits that decide your data design before anyone writes Liquid.

## Learning goals
- You can build smart collections from product fields and metafield conditions, and know which metafield types are allowed.
- You can set up Search & Discovery filters, synonyms and product recommendations, and know which metafield types can be filters.
- You can render storefront filters from `collection.filters` for `list`, `boolean` and `price_range` types, with active-filter chips and sorting.
- You can build filter URLs by hand (`filter.p.m.custom.play_style=console`) and link to them from menus.
- You can render a nested menu as a mega menu, and wire predictive search to `/search/suggest`.

## Concepts

### Collections built from conditions

In the current admin a collection is filled from **sources**. A new collection starts with a **Products** source; you can switch a source to **Variants**, or add more sources (other collections, apps, hand-picked items) with **Add source**, up to 10 per collection. Inside a source, **Add condition** builds rules, and you choose **Match all conditions** or **Match any condition**. A Products source can also have an **Exclude** section (category, tag, type or vendor only). Each source allows up to 60 condition values.

Condition fields and operators:

| Field | Operators |
|---|---|
| Title, variant title, type, vendor | is, is not, starts with, ends with, contains, doesn't contain |
| Category (with subcategories option), tag, status | is, is not |
| Price, weight, inventory stock | is, is not (not for stock), greater than, less than |
| Compare-at price | as price, plus is set / is not set |
| Metafield: true/false | is |
| Metafield: integer, decimal, rating | is, greater than, less than |
| Metafield: single-line text, metaobject reference (single or list) | is |

To use a metafield, its definition needs **Use as a condition in collections** turned on (the `smartCollectionCondition` capability in the API). A store can turn it on for up to 128 product and 128 variant definitions.

So for Branch Play:

```
all-gaming         Products source, match all:
                     play_style is any of [competitive-pc, console, sim-racing, streaming, small-space]
gaming-chairs      same condition  AND  product type is "Chair"
gaming-desks       same condition  AND  product type is "Desk"
gaming-setup-gear  gear_type is any of [screens, cables, storage, comfort, audio-light]
```

**Gotcha:** `custom.fits_desks` is a `list.product_reference`, and reference lists to products are not allowed as conditions or as filters. That's fine for display (Module 5), but a "works with my desk" filter needs a different field. Two honest options: a mirror field `custom.fits_desk_names` (list of single-line text with the desk names as choices), or a `desk` metaobject referenced with `list.metaobject_reference`, which works for both conditions and filters. The mirror field is quicker; the metaobject is cleaner. Decide in the data model, not in Liquid.

**Sort order** is set per collection in the admin: manual, best-selling, alphabetical, price, and date created. The theme sees it as `collection.default_sort_by`, and a `?sort_by=` URL parameter overrides it per visit.

### Menus and the mega menu

Menus (Content → Menus) are plain nested links, up to three levels. A link can point at a collection, product, page, blog or any URL, including a filtered collection URL. A mega menu is just a theme's way of drawing level 2 as columns and level 3 as the links in each column:

```
Gaming                         ← level 1, the top bar
├── Shop by category           ← level 2, a column heading
│   ├── Gaming chairs          ← level 3, links
│   └── Gaming desks
└── Shop by play style
    ├── Console                → /collections/all-gaming?filter.p.m.custom.play_style=console
    └── Sim racing
```

```liquid
{%- for link in section.settings.menu.links -%}
  {%- if link.links.size > 0 -%}
    <details class="mega">
      <summary {% if link.child_active %}aria-current="true"{% endif %}>{{ link.title }}</summary>
      <div class="mega__panel">
        {%- for column in link.links -%}
          <div class="mega__column">
            <a href="{{ column.url }}" class="mega__heading">{{ column.title }}</a>
            <ul>
              {%- for child in column.links -%}
                <li><a href="{{ child.url }}" {% if child.current %}aria-current="page"{% endif %}>{{ child.title }}</a></li>
              {%- endfor -%}
            </ul>
          </div>
        {%- endfor -%}
      </div>
    </details>
  {%- else -%}
    <a href="{{ link.url }}">{{ link.title }}</a>
  {%- endif -%}
{%- endfor -%}
```

When a link points at a collection, `link.type` is `collection_link` and `link.object` is the collection, so a column can show `link.object.featured_image`.

**Horizon does this for you:** [blocks/_header-menu.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/_header-menu.liquid) has a `menu_style` setting (text, featured collections, featured products) and passes each top link to [snippets/mega-menu-list.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/mega-menu-list.liquid), which sorts child links by `type` (line 44) to pull collection images. Hover, focus and keyboard behaviour live in [assets/header-menu.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/header-menu.js); mobile uses [snippets/header-drawer.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/header-drawer.liquid).

### Search & Discovery: the admin side of finding things

Shopify's free **Search & Discovery** app (Apps → Search & Discovery) owns four things:

- **Filters.** Standard sources: availability, category, price, product type, tags, vendor. Custom sources: product options, product metafields, variant metafields, category metafields. Metafield filters support single-line text (single or list), integer, decimal, true/false and metaobject reference (single or list). Up to 25 filters per store. A filter can show up to 100 values, and you can rename it, group values and sort them.
- **Synonyms.** Groups like "desk, table, workstation" so a search for one finds the others.
- **Product boosts** and **search settings** (for example, where sold-out products appear).
- **Product recommendations.** *Related* products (substitutes) are generated automatically; you can add your own. *Complementary* products (add-ons) are hand-picked in the app, up to 10 per product, and only show if they're active and in stock. The theme fetches both from `/recommendations/products?product_id=…&intent=related|complementary`.

**Gotcha:** a filter value's label is the stored value. If `play_style` stores `competitive-pc`, the sidebar says "competitive-pc". Either store readable values ("Competitive PC") and live with encoded URLs, or store slugs and map them to labels in the theme. Pick one before the CSV import.

### Storefront filtering in Liquid

Filters are just URL parameters on a collection or search page. Values in one filter combine with OR; different filters combine with AND:

```
/collections/all-gaming
  ?filter.p.m.custom.play_style=console          product metafield
  &filter.p.m.custom.play_style=small-space      OR within a filter
  &filter.v.price.gte=100&filter.v.price.lte=500 price range (variant level)
  &filter.v.availability=1                       in stock
  &filter.v.option.colour=Black                  variant option
  &sort_by=price-ascending
```

`p` means a product-level filter, `v` a variant-level one, and `m` a metafield. A filter only works if it exists in Search & Discovery first, and `collection.filters` is empty for collections with more than 5,000 products.

The theme loops `collection.filters` (or `search.filters`). Each `filter` has a `type`:

| `filter.type` | Use | Key fields |
|---|---|---|
| `list` | checkboxes or swatches | `values`, `active_values`, `operator`, `presentation` (text, swatch, image) |
| `boolean` | one toggle | `true_value`, `false_value` |
| `price_range` | two number inputs | `min_value`, `max_value`, `range_max` |

Each `filter_value` has `label`, `value`, `count`, `active`, `param_name`, `url_to_add` and `url_to_remove`. A plain GET form is all you need, because the input names are the URL parameters:

```liquid
<form action="{{ collection.url }}" method="get">
  <input type="hidden" name="sort_by" value="{{ collection.sort_by | default: collection.default_sort_by }}">
  {%- for filter in collection.filters -%}
    <fieldset>
      <legend>{{ filter.label }}</legend>
      {%- case filter.type -%}
        {%- when 'list' -%}
          {%- for value in filter.values -%}
            <label>
              <input type="checkbox" name="{{ value.param_name }}" value="{{ value.value }}"
                {% if value.active %}checked{% endif %}
                {% if value.count == 0 and value.active == false %}disabled{% endif %}>
              {{ value.label }} ({{ value.count }})
            </label>
          {%- endfor -%}
        {%- when 'boolean' -%}
          <label>
            <input type="checkbox" name="{{ filter.true_value.param_name }}" value="{{ filter.true_value.value }}"
              {% if filter.true_value.active %}checked{% endif %}>
            {{ filter.true_value.label }}
          </label>
        {%- when 'price_range' -%}
          <input type="number" name="{{ filter.min_value.param_name }}"
            value="{% if filter.min_value.value %}{{ filter.min_value.value | money_without_currency | replace: ',', '' }}{% endif %}"
            placeholder="0">
          <input type="number" name="{{ filter.max_value.param_name }}"
            value="{% if filter.max_value.value %}{{ filter.max_value.value | money_without_currency | replace: ',', '' }}{% endif %}"
            placeholder="{{ filter.range_max | money_without_currency | replace: ',', '' }}">
      {%- endcase -%}
    </fieldset>
  {%- endfor -%}
  <button type="submit">Apply</button>
</form>
```

Active-filter chips use the remove URLs, so each is just a link:

```liquid
{%- for filter in collection.filters -%}
  {%- for value in filter.active_values -%}
    <a href="{{ value.url_to_remove }}">{{ filter.label }}: {{ value.label }} ×</a>
  {%- endfor -%}
  {%- if filter.type == 'price_range' -%}
    {%- if filter.min_value.value or filter.max_value.value -%}
      <a href="{{ filter.url_to_remove }}">{{ filter.label }} ×</a>
    {%- endif -%}
  {%- endif -%}
{%- endfor -%}
<a href="{{ collection.url }}?sort_by={{ collection.sort_by }}">Clear all</a>
```

**Gotcha:** Liquid evaluates `and`/`or` right to left with no brackets, so `if a and b or c` rarely means what you meant. Nest the `if`s, as above.

**Gotcha:** price inputs are in the shop's currency units, not cents. That's why the example formats with `money_without_currency` and strips thousands separators.

**Horizon does this for you:** [blocks/filters.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/filters.liquid) is the production version. It counts active values per type (lines 43–56), builds `results_url` for collections or search, and switches between a sidebar, a horizontal bar and a mobile drawer with the `filter_style` setting (line 1317). The list and price UIs are [snippets/list-filter.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/list-filter.liquid) and [snippets/price-filter.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/price-filter.liquid); chips are [snippets/filter-remove-buttons.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/filter-remove-buttons.liquid). [assets/facets.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/facets.js) submits without a page reload by re-rendering the section. The same block is reused on search in [sections/search-results.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/search-results.liquid) line 38.

### Predictive search

Predictive search is the dropdown while typing. The endpoint is `/{locale}/search/suggest`; it returns JSON (`suggest.json`) or, with `section_id`, a rendered section where the `predictive_search` object is filled:

```
input (debounced 300 ms)
  → GET {{ routes.predictive_search_url }}?q=des&resources[type]=product,collection,query&section_id=predictive-search
  → sections/predictive-search.liquid renders predictive_search.resources.products …
  → swap the HTML into the dropdown
```

`resources[limit]` is 1–10, `resources[limit_scope]` is `all` or `each`, and the endpoint answers `417` for unsupported storefront languages, so handle that by hiding the dropdown. Search & Discovery synonyms and settings apply here too.

**Horizon does this for you:** [sections/predictive-search.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/predictive-search.liquid) and [assets/predictive-search.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/predictive-search.js) (the request is built in `#getSearchResults`, around line 328, using `routes.predictive_search_url` and `resources[limit_scope]=each`).

## Read
- [Storefront filtering](https://shopify.dev/docs/storefronts/themes/navigation-search/filtering/storefront-filtering): URL parameter formats, AND/OR logic, supported metafield types.
- [Support storefront filtering](https://shopify.dev/docs/storefronts/themes/navigation-search/filtering/storefront-filtering/support-storefront-filtering): the full form example and the 5,000-product limit.
- [filter object](https://shopify.dev/docs/api/liquid/objects/filter): every field, including `operator` and `presentation`.
- [Use metafield capabilities](https://shopify.dev/docs/apps/build/metafields/use-metafield-capabilities): the smart collection capability, its allowed types, and creating collections with metafield conditions by API.
- [Navigation](https://shopify.dev/docs/storefronts/themes/navigation-search/navigation) and the [link object](https://shopify.dev/docs/api/liquid/objects/link): three levels, `current`, `child_active`, `type`, `object`.
- [Add predictive search to your theme](https://shopify.dev/docs/storefronts/themes/navigation-search/search/predictive-search) and the [Predictive Search API](https://shopify.dev/docs/api/ajax/reference/predictive-search): the section-based pattern and the parameters.
- [Product Recommendations API](https://shopify.dev/docs/api/ajax/reference/product-recommendations): `intent=related` versus `complementary`.
- In the Shopify Help Center, read "How collection conditions work" and "Adding filters with Shopify Search & Discovery" (search those titles at help.shopify.com) for the admin screens.

## Watch
- [Shopify Search & Discovery App - Set Up Filters, Search, Product Recommendations & More](https://www.youtube.com/watch?v=rrp8YlwllGQ) — Stacking Context - Shopify Development Tutorials, Mar 2025, ~14 min. The admin side in one sitting: filters, synonyms, boosts, related and complementary products.
- [Building A Collection Storefront Filter From Scratch (Beginner Shopify Theme Development Tutorial)](https://www.youtube.com/watch?v=4_BJFIPpBUo) — Bosidev | Shopify Developer, Sep 2025, ~33 min. Watch 00:36–17:26 for the S&D setup, the Liquid layout and the no-reload JavaScript; compare his code with Horizon's `blocks/filters.liquid`.

## Exercises

You need products with `custom.play_style`, `custom.gear_type` and prices filled in (Module 5, or the Stage 3 CSV import), with product types set (Chair, Desk, Setup gear).

### Warm-up (15–30 min)
1. In **Settings → Custom data → Products**, open `play_style` and `gear_type` and turn on use as a collection condition.
2. Create `all-gaming` and `gaming-chairs` as in the diagram above. Set `gaming-chairs` to sort by price, low to high.
3. Open both in the sandbox and add `?sort_by=title-ascending` to one.

**Done when:** both collections list the right products without any being added by hand, and the sort parameter overrides the default.

### Build (1–3 h)

**Part A: admin setup**
1. Install **Search & Discovery**. Under **Filters**, keep Availability and Price, and add Play style (product metafield `custom.play_style`) and Gear type (`custom.gear_type`).
2. Add one synonym group: `desk, table, workstation`.
3. Under **Product recommendations**, give the chair three complementary products (footrest, chair mat, desk mat or whatever exists).

**Part B: the filter sidebar**
1. In the sandbox [sections/collection.liquid](../course-theme/sections/collection.liquid), add the filter form, active-filter chips and "Clear all" around your Module 4 grid.
2. Move your Module 4 sort select inside the same form (in place of the hidden `sort_by` input) so sorting doesn't drop filters.
3. Show the result count (`collection.products_count`) and keep the empty state from Module 4 with a "Clear filters" link.

<details><summary>Hint</summary>
If <code>collection.filters</code> is empty: check that the filters exist in Search & Discovery, that at least one product in the collection has a value for that field, and that you're on a collection page, not the home page.
</details>

**Part C: the Gaming mega menu**
1. In **Content → Menus → Main menu**, add **Gaming** with two children, **Shop by category** and **Shop by play style**. Under the first, link `gaming-chairs`, `gaming-desks` and `gaming-setup-gear`. Under the second, add five links to `/collections/all-gaming?filter.p.m.custom.play_style=<value>`.
2. Render it in the sandbox header as columns, as in the Concepts code. Show the collection image when a level-2 link is a collection.
3. Make it usable from the keyboard: Tab reaches every link, Escape closes the panel.

<details><summary>Hint: Escape</summary>
<code>&lt;details&gt;</code> opens and closes on Enter and Space for free. For Escape, a few lines of JavaScript on a custom element: listen for <code>keydown</code>, remove the <code>open</code> attribute, focus the <code>&lt;summary&gt;</code>.
</details>

**Done when:**
- Ticking Console and Small space shows products with either style; adding a price range narrows further; the URL shows all three parameters.
- Each chip removes only its own filter, and "Clear all" keeps the sort.
- Gaming → Shop by play style → Console lands on `all-gaming` with Console already ticked and the right count.
- `shopify theme check --path course-theme` reports no offenses.

### Stretch (optional)
**Predictive search dropdown.**
1. Create `sections/predictive-search.liquid` that renders up to four products (image, title, price), matching collections and query suggestions from `predictive_search.resources`.
2. Wrap the header search input in a custom element that debounces input by 300 ms and fetches `{{ routes.predictive_search_url }}?q=…&section_id=predictive-search&resources[type]=product,collection,query&resources[limit]=4&resources[limit_scope]=each`.
3. Use the ARIA combobox pattern (`role="combobox"`, `aria-expanded`, `aria-controls`) and let arrow keys move through results.

**Done when:** typing "des" shows desks within half a second, "workstation" finds desks through your synonym, and an empty query closes the dropdown.

## Check yourself

<details><summary>Which metafield types can drive a smart collection condition, and which can be a storefront filter?</summary>
Conditions: true/false, integer, decimal, rating, single-line text and metaobject reference (single or list for text and references). Filters: single-line text (single or list), integer, decimal, true/false, metaobject reference (single or list). Product reference lists are neither.
</details>

<details><summary>A merchandiser wants a "Works with the Tria desk" filter. Your <code>fits_desks</code> field is a list of product references. What do you propose?</summary>
A filterable field: a list of single-line text desk names kept in sync, or desk metaobjects referenced with a metaobject reference list. Keep the product references for display and cross-sell.
</details>

<details><summary>How do filter values combine?</summary>
OR within one filter, AND across filters. Some list filters (tags, list text and list metaobject reference metafields) can be set to AND, shown as <code>filter.operator</code>.
</details>

<details><summary>Why use a GET form rather than JavaScript state for filters?</summary>
The URL is the state: it's shareable, bookmarkable, works with the back button, and menus can link to it. JavaScript can then enhance it by re-rendering the section instead of reloading.
</details>

<details><summary>Why might <code>collection.filters</code> be empty on a real store?</summary>
No filters set up in Search & Discovery, no product in the collection has a value for the field, or the collection has more than 5,000 products.
</details>

<details><summary>Related versus complementary recommendations?</summary>
Related are substitutes, generated automatically. Complementary are add-ons picked by hand in Search & Discovery (up to 10). Request them with <code>intent=related</code> or <code>intent=complementary</code>.
</details>

## In the capstone
- **Stage 4, collections:** `all-gaming`, `gaming-chairs`, `gaming-desks` and `gaming-setup-gear` are built exactly as in the warm-up, from `play_style`, `gear_type` and product type.
- **Stage 4, filters:** play style, gear type and price come straight from Search & Discovery into Horizon's `blocks/filters.liquid`. The "works with my desk" filter needs the extra field described above; add it to the Stage 3 data model before the CSV import.
- **Stage 4, Gaming menu:** the four-column mega menu is the same menu data, drawn by Horizon's `_header-menu` block, with play-style links that land pre-filtered.
- **Stage 7, analytics:** the `collection_filter` event fires from the filter form's change, and the URL already carries everything to log.

## Proof for your portfolio
- [ ] Commit the filter sidebar and mega menu in `course-theme/`.
- [ ] Screenshot a collection with two filters active, the chips and the count.
- [ ] Screenshot the collection condition screen for `gaming-chairs`.
- [ ] In PROGRESS.md, write the `fits_desks` filter problem and your fix in three sentences. Interviewers like hearing that you found a platform limit before it bit.
