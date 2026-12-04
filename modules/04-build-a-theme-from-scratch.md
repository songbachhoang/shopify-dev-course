# Module 04: Build the core pages from scratch

> **Time:** about 6 hours · **You'll build:** working product, collection, cart, header, search, 404 and SEO in the Skeleton sandbox · **Prerequisites:** Modules 2 and 3

## Why this matters
Horizon gives you all of these pages for free, which is exactly why you should build them once by hand. When a merchandiser asks why a sold-out size still shows, why a menu link 404s, or why the cart lost an engraving, the answer is in code you'll have written yourself. On a Plus brand team you rarely start a theme from zero, but you constantly change these exact files, and you need to know which parts Shopify owns and which parts the theme owns.

## Learning goals
- You can build a variant picker the way shopify.dev now recommends: `product.options_with_values`, `product_option_value`, and a Section Rendering API refresh.
- You can show the right price, compare-at price, media and stock state for the selected variant, and add it to the cart with `{% form 'product' %}`.
- You can paginate and sort a collection and handle the empty state.
- You can build a cart page that updates quantities, keeps line item properties and takes a cart note.
- You can render a nested menu from a `link_list` setting, a search page and a 404 that help the customer move on.
- You can explain what `page_title`, `page_description` and `canonical_url` do and where Shopify fills them in.

## Concepts

All work happens in [course-theme/](../course-theme/). Start the preview from the `shopify-course/` folder:

```bash
shopify theme dev --store branch-play-demo.myshopify.com --path course-theme --port 9293
```

### What Skeleton gives you, and what's wrong with it

Open [sections/product.liquid](../course-theme/sections/product.liquid). It works, but has four problems:

1. It prints `product.price`, the lowest price of any variant, not the selected variant's price.
2. It loops `product.variants` into one `<select>`. Since the high-variant change, `product.variants` returns at most 250 variants, so this pattern silently drops variants on big products.
3. It ignores compare-at prices, stock and variant images.
4. The quantity input is `type="text"`.

### The product page: one selected variant drives everything

Every product page answers one question: which variant is selected right now? Shopify answers it for you:

```
URL                                   → what Liquid sees
/products/ergonomic-chair-pro         → selected_variant = nil
/products/...?variant=4567            → selected_variant = variant 4567
/products/...?option_values=11,22     → the variant with those option values (or nil)

product.selected_or_first_available_variant
  = selected variant, else first in-stock variant, else first variant
```

Assign it once and drive everything from it:

```liquid
{%- liquid
  assign current_variant = product.selected_or_first_available_variant
  assign featured_media = current_variant.featured_media | default: product.featured_media
-%}

<p class="price">
  {{ current_variant.price | money }}
  {%- if current_variant.compare_at_price > current_variant.price -%}
    <s>{{ current_variant.compare_at_price | money }}</s>
  {%- endif -%}
</p>
```

**Gotcha:** if the buyer picks a combination that doesn't exist (say Cream in a size you never made), both `selected_variant` and `selected_or_first_available_variant` return `nil`. Your template has to say "Unavailable" instead of printing an empty price.

### The current way to render options

shopify.dev's "Support high-variant products" guide is the reference. Render options with `product.options_with_values`; each `option.values` item is a `product_option_value` with these fields:

| Field | Use it for |
|---|---|
| `selected` | Check the radio for the current selection |
| `available` | Grey out values with nothing in stock (given the options chosen before it) |
| `id` | Build the `option_values` URL parameter |
| `variant` | The variant this value leads to, combined with the other selected values (may be `nil`) |
| `product_url` | Combined listings: this value lives on a sibling product |
| `swatch` | Colour or image swatch set in the admin |

```liquid
{% form 'product', product %}
  <input type="hidden" name="id" value="{{ current_variant.id }}">

  {%- unless product.has_only_default_variant -%}
    {%- for option in product.options_with_values -%}
      <fieldset>
        <legend>{{ option.name }}</legend>
        {%- for option_value in option.values -%}
          <label>
            <input
              type="radio"
              name="{{ option.name | handleize }}"
              value="{{ option_value | escape }}"
              data-option-value-id="{{ option_value.id }}"
              {% if option_value.selected %}checked{% endif %}
            >
            {{ option_value }}
            {%- unless option_value.available %} (sold out){% endunless -%}
          </label>
        {%- endfor -%}
      </fieldset>
    {%- endfor -%}
  {%- endunless -%}

  <input type="number" name="quantity" min="1" value="1">
  <button type="submit" {% unless current_variant.available %}disabled{% endunless %}>Add to cart</button>
  {{ form | payment_button }}
{% endform %}
```

The radios have no `name="id"`: they only describe the selection. The hidden `id` input is what `/cart/add` reads. When a radio changes, a small script collects the checked `data-option-value-id`s and asks Shopify to re-render the section for that selection:

```
change → GET /products/handle?section_id=<section.id>&option_values=11,22
       → Shopify renders just this section, with the new selected variant
       → swap the section's HTML, update the URL to ?variant=<id>
```

That request is the [Section Rendering API](https://shopify.dev/docs/api/ajax/section-rendering): any section, rendered on its own, for any URL. The server stays the single source of truth for price, stock and media, so you never ship all variants to the browser as JSON. shopify.dev also notes that themes are no longer required to support shoppers with JavaScript turned off.

Wrap the section in a custom element (a plain `class extends HTMLElement`, no framework) and listen for `change` on the element itself, so the listener survives when you replace its inner HTML.

**Line item properties** ride along with the form. Any input named `properties[Something]` inside `{% form 'product' %}` is stored on the cart line. Start the name with an underscore (`properties[_setup]`) and checkout hides it from the customer. Two adds of the same variant with different properties become two separate cart lines.

**Horizon does this for you:** [templates/product.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/templates/product.json) assembles the `product-information` section from blocks (`_product-media-gallery`, `price`, `variant-picker`, `buy-buttons` with `quantity`, `add-to-cart` and `accelerated-checkout`). The picker markup is [snippets/variant-main-picker.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/variant-main-picker.liquid) (the loop starts at line 56, with swatches and the combined-listing fallback). [assets/variant-picker.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/variant-picker.js) builds the same `option_values` URL at line 272 and morphs only the changed DOM, and [assets/variant-resolution.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/variant-resolution.js) stops a fast click from adding a stale variant. Product structured data is printed at the top of [sections/product-information.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/product-information.liquid).

### The collection page: paginate, sort, empty state

A `for` loop stops at 50 items, so collections always go through `paginate` (up to 50 products per page for `collection.products`):

```liquid
{%- assign sort_by = collection.sort_by | default: collection.default_sort_by -%}

<form action="{{ collection.url }}" method="get">
  <select name="sort_by" onchange="this.form.submit()">
    {%- for option in collection.sort_options -%}
      <option value="{{ option.value }}" {% if option.value == sort_by %}selected{% endif %}>
        {{ option.name }}
      </option>
    {%- endfor -%}
  </select>
</form>

{% paginate collection.products by 24 %}
  {%- if collection.products.size == 0 -%}
    <p>Nothing here yet. <a href="{{ routes.all_products_collection_url }}">See all products</a></p>
  {%- else -%}
    {%- for product in collection.products -%} … {%- endfor -%}
    {{ paginate | default_pagination }}
  {%- endif -%}
{% endpaginate %}
```

`sort_by` values are fixed: `manual`, `best-selling`, `title-ascending`, `title-descending`, `price-ascending`, `price-descending`, `created-ascending`, `created-descending`. The default comes from the collection's admin page. Filters (Module 6) go in the same form.

**Gotcha:** the empty state is not only for empty collections. Once filters exist, "no products match these filters" is the common case, and it needs a way out.

**Horizon does this for you:** [sections/main-collection.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-collection.liquid) paginates at line 60 (24 per page with infinite scroll, or a merchant setting), renders the `filters` block at line 47, and each card is the `_product-card` theme block. The empty state is in [snippets/product-grid.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/product-grid.liquid) at line 110, sorting in [snippets/sorting.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/sorting.liquid).

### The cart page: one form, three jobs

```liquid
<form action="{{ routes.cart_url }}" method="post">
  {%- for item in cart.items -%}
    {{ item.product.title }}
    {%- for property in item.properties -%}
      {%- assign first_char = property.first | slice: 0 -%}
      {%- if property.last != blank and first_char != '_' -%}
        <p>{{ property.first }}: {{ property.last }}</p>
      {%- endif -%}
    {%- endfor -%}
    <input type="number" name="updates[]" value="{{ item.quantity }}" min="0">
    {{ item.final_line_price | money }}
    <a href="{{ item.url_to_remove }}">Remove</a>
  {%- endfor -%}

  <textarea name="note">{{ cart.note }}</textarea>
  <button type="submit">Update</button>
  <button type="submit" name="checkout">Check out</button>
</form>
```

Posting to `/cart` updates quantities (`updates[]`, one per line, in order) and the note. A submit with `name="checkout"` saves and goes to checkout. Use `final_line_price`, not `price × quantity`, so automatic discounts show.

**Gotcha:** Liquid gives you every property, including the underscore ones. Hiding `_` properties is your job in the theme; checkout hides them on its own.

**Horizon does this for you:** [sections/main-cart.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-cart.liquid) plus [snippets/cart-products.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/cart-products.liquid), which hides underscore properties the same way (around line 255). Quantity changes go through the Cart Ajax API in [assets/component-cart-quantity-selector.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/component-cart-quantity-selector.js), and the cart note is a theme setting (`show_cart_note`) handled in [snippets/cart-summary.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/cart-summary.liquid) and [assets/cart-note.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/cart-note.js).

### The header: menus are data, nesting is up to three levels

Menus live under **Content → Menus**. A `link_list` setting lets the merchant pick one; `section.settings.menu.links` gives you the top level, and each `link.links` the next. Menus nest up to three levels.

```liquid
{%- for link in section.settings.menu.links -%}
  {%- if link.links.size > 0 -%}
    <details>
      <summary>{{ link.title }}</summary>
      <ul>
        {%- for child in link.links -%}
          <li><a href="{{ child.url }}" {% if child.current %}aria-current="page"{% endif %}>{{ child.title }}</a></li>
        {%- endfor -%}
      </ul>
    </details>
  {%- else -%}
    <a href="{{ link.url }}">{{ link.title }}</a>
  {%- endif -%}
{%- endfor -%}
```

Useful `link` fields: `current` (this is the page you're on), `active` and `child_active` (you're inside it), `type` (`collection_link`, `product_link`, `http_link`…) and `object` (the linked collection or product, so you can show its image). You can also read a menu by handle anywhere with `linklists['main-menu']`, but a setting is better: the merchant can change it without code.

**Horizon does this for you:** [blocks/_header-menu.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/_header-menu.liquid) loops the menu at line 95 and hands each top link with children to [snippets/mega-menu-list.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/mega-menu-list.liquid), which groups child links by `type` to show collection images. The mobile menu is a separate drawer, [snippets/header-drawer.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/header-drawer.liquid).

### Search and 404

The search form is a GET to `routes.search_url` with `q`. Optional parameters narrow it: `type=product` (product results only), `options[unavailable_products]=last`, `options[prefix]=last`. Results can be products, articles or pages, so check before printing a price. Skeleton's [sections/search.liquid](../course-theme/sections/search.liquid) is already close; you'll add a product-only mode and an empty state that suggests a collection.

A 404 page has no special object. Its job is to get the customer moving: a search box and a link to the main collection.

**Horizon does this for you:** [sections/search-results.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/search-results.liquid) (paginated results with the same `filters` block), [sections/predictive-search.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/predictive-search.liquid) for the dropdown (Module 6), and [sections/main-404.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-404.liquid).

### SEO basics: three globals and one snippet

Shopify fills three global objects per page from the admin's "Search engine listing" fields: `page_title`, `page_description` and `canonical_url` (the one URL search engines should index, without filter or sort parameters). Skeleton's [snippets/meta-tags.liquid](../course-theme/snippets/meta-tags.liquid) already uses all three, plus Open Graph tags and `{{ product | structured_data }}` for Product JSON-LD. Horizon's [snippets/meta-tags.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/meta-tags.liquid) is nearly identical and is rendered from [layout/theme.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/layout/theme.liquid) line 20.

**Gotcha:** `canonical_url` drops `?variant=` and filter parameters on purpose. Don't build your own canonical from `request.path` plus query strings, or every filter combination becomes a duplicate page.

## Read
- [Support high-variant products](https://shopify.dev/docs/storefronts/themes/product-merchandising/variants/support-high-variant-products): the current option picker pattern and why `product.variants` is capped at 250.
- [Support product variants](https://shopify.dev/docs/storefronts/themes/product-merchandising/variants): deep links with `?variant=` and `?option_values=`, and keeping media and price in sync.
- [product_option_value object](https://shopify.dev/docs/api/liquid/objects/product_option_value): the six fields in the table above.
- [Section Rendering API](https://shopify.dev/docs/api/ajax/section-rendering): how `?section_id=` works.
- [Product template](https://shopify.dev/docs/storefronts/themes/architecture/templates/product/overview): the product form, quantity, accelerated checkout and line item properties.
- [Cart template](https://shopify.dev/docs/storefronts/themes/architecture/templates/cart): updates, removal, notes, attributes and properties.
- [Navigation](https://shopify.dev/docs/storefronts/themes/navigation-search/navigation) and [Storefront search](https://shopify.dev/docs/storefronts/themes/navigation-search/search): menus up to three levels, and the search parameters.
- [Add SEO metadata](https://shopify.dev/docs/storefronts/themes/seo/metadata): `page_title`, `page_description`, `canonical_url`.

## Watch
- [Shopify Theme Development: Building A Variant Picker FROM SCRATCH (Beginner tutorial)](https://www.youtube.com/watch?v=Q5i-uBvG_Hc) — Bosidev | Shopify Developer, Sep 2025, ~26 min. Watch 00:35–12:57 for the theory of variant selection and the variant-change script, then compare his approach with the `option_values` pattern above.
- [Horizon under the hood | Editions.dev 2025](https://www.youtube.com/watch?v=71ZgGb-gf5Y) — ShopifyDevs, Jul 2025, ~34 min. How Horizon splits pages into theme blocks, so you can map what you built by hand onto Horizon's files.

## Exercises

Make sure the store has at least one product with two options. The Ergonomic Chair Pro from Module 1 has Colour (Black, Cream). Add a second option, Base (Standard, Tall), and set a compare-at price of 549 on Black/Standard. Leave Cream/Tall out of stock (inventory 0, don't continue selling).

### Warm-up (15–30 min)
1. Start the sandbox preview and open the chair at http://127.0.0.1:9293.
2. Open `/products/ergonomic-chair-pro?variant=<id>` for the Cream/Standard variant (copy the ID from the admin URL of that variant). Note what the price shows and why.
3. In [sections/product.liquid](../course-theme/sections/product.liquid), list every line that ignores the selected variant.

**Done when:** you can name the four problems listed in Concepts and point at the line for each.

### Build (1–3 h per stage; commit after each)

**Stage A: product page**
1. Replace the `<select>` with the `options_with_values` radios. Keep a hidden `name="id"` input.
2. Drive price, compare-at, featured media and the button state from `current_variant`, and print "Unavailable" when it's `nil`.
3. Add a custom element that refreshes the section with `?section_id=…&option_values=…` and updates the address bar to `?variant=<id>`.
4. Add a hidden `properties[_source]` input with the value `pdp` and a visible `properties[Engraving]` text input.

<details><summary>Hint</summary>
Inside the section, <code>section.id</code> is the ID to send as <code>section_id</code>. Put it on your custom element as a data attribute. The response is the full section wrapper, so parse it with <code>DOMParser</code> and copy the inner HTML of your element across.
</details>

**Stage B: collection page**
1. Add sorting with `collection.sort_options` and the 24-per-page `paginate`.
2. Show the variant compare-at on cards (`product.compare_at_price > product.price`).
3. Add an empty state with a link out.

**Stage C: cart page**
1. Show variant title (unless `product.has_only_default_variant`), visible properties, `final_line_price` and `cart.total_price`.
2. Add number inputs for `updates[]`, a cart note, Update and Check out buttons, and an empty-cart message.

**Stage D: header, search, 404, SEO**
1. In **Content → Menus**, give the main menu a "Gaming" item with two children, and one child with its own two children.
2. Render the three levels in [sections/header.liquid](../course-theme/sections/header.liquid) with `<details>`, and mark the current link with `aria-current`.
3. Add a "products only" checkbox to the search form (`type=product`) and a better no-results message.
4. Add a search box to the 404 section.
5. In the meta-tags snippet, add `<meta name="robots" content="noindex">` on search result pages (`request.page_type == 'search'`).

**Done when:**
- Picking Cream then Tall shows "sold out" on Tall, disables the button, and the URL changes to `?variant=…` without a full page load.
- Black/Standard shows 499 with 549 struck through.
- An engraved chair and a plain chair sit on separate cart lines; the engraving shows in the cart and `_source` doesn't.
- Changing a quantity to 0 and pressing Update removes the line; the cart note survives a reload.
- The Gaming menu opens three levels deep, `/search?q=chair&type=product` shows only products, and `/nope` shows your 404 with a search box.
- `shopify theme check --path course-theme` reports no offenses.

### Stretch (optional)
**Variant image switching without a framework.** Make the main image change the instant a colour is clicked, before the section refresh returns.
1. Render every product image as a thumbnail with `data-media-id="{{ media.id }}"`.
2. On each option radio, add `data-media-id="{{ option_value.variant.featured_media.id }}"` when that variant has media.
3. In your custom element's `change` handler, show the matching image immediately, then let the section refresh confirm it.

<details><summary>Hint</summary>
Assign each variant its image in the admin first (Products → the chair → a variant → image). <code>option_value.variant</code> can be <code>nil</code> for impossible combinations, so guard it. Keep the swap to toggling a class or the <code>hidden</code> attribute; don't rebuild the gallery in JavaScript.
</details>

**Done when:** clicking Cream swaps the photo with no network wait, and the Network tab still shows exactly one section request per click.

## Check yourself

<details><summary>Why not loop <code>product.variants</code> to build the picker?</summary>
It returns at most 250 variants, so large products and combined listings break, and it ships every variant to the page. Rendering <code>options_with_values</code> and fetching the next state with <code>option_values</code> scales and keeps the server as the source of truth.
</details>

<details><summary>What does <code>selected_or_first_available_variant</code> return, and when is it <code>nil</code>?</summary>
The variant chosen by the URL, otherwise the first variant in stock, otherwise the first variant. It's <code>nil</code> when the URL's option values describe a combination that doesn't exist.
</details>

<details><summary>A customer adds the same chair twice, once with an engraving. How many cart lines, and why?</summary>
Two. Lines are keyed by variant plus properties, so different properties make a separate line.
</details>

<details><summary>What's the difference between <code>product_option_value.available</code> and <code>variant.available</code>?</summary>
<code>available</code> on the option value is "top-down": is anything purchasable under this value given the earlier choices. <code>variant.available</code> is about that exact combination. They give different picker UX; Shopify's guide describes both.
</details>

<details><summary>Why does <code>canonical_url</code> ignore <code>?variant=</code> and filter parameters?</summary>
So search engines index one URL per product or collection instead of thousands of near-duplicates.
</details>

<details><summary>Where do <code>page_title</code> and <code>page_description</code> come from?</summary>
The "Search engine listing" fields on each product, collection or page in the admin, with Shopify's defaults (title, description) when those are empty. The theme only prints them.
</details>

## In the capstone
- **Stage 5, setup builder:** a setup adds several lines at once; tag each with a hidden `properties[_setup]` (for example `competitive-pc`) so the cart transform Function in Stage 6 can find them, and so the cart page can group them.
- **Stage 4, Gaming menu:** the three-level menu you rendered here is the data behind Horizon's mega menu in [blocks/_header-menu.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/_header-menu.liquid).
- **Stage 8, SEO:** you'll check `page_title`, meta descriptions and Product structured data on the live dev store, using the same snippet.

## Proof for your portfolio
- [ ] Commit each stage in `course-theme/` with a message that names the stage.
- [ ] Screen-record the variant picker switching colour and base, including the sold-out state and the URL change.
- [ ] Screenshot the cart showing two chair lines, one with an engraving.
- [ ] In PROGRESS.md, write three sentences: what was wrong with Skeleton's product section, what you changed, and how Horizon solves the same thing.
