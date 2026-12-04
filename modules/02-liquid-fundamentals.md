# Module 2: Liquid fundamentals

> **Time:** about 5 hours · **You'll build:** a documented product-card snippet, a styled collection loop, a free-shipping message, and the Branch Play setup price summary · **Prerequisites:** Module 0, Module 1

## Why this matters
Liquid is the language every Shopify theme is written in. It reads store data (products, cart, settings, metafields) and prints HTML on the server. You can't build a section, fix a price display or read a metafield without it. On a brand team the Liquid you write runs on every page view, so it has to be correct in edge cases (no image, no compare-at price, empty collection) and readable by the next developer.

## Learning goals
- You can tell objects, tags and filters apart, and output from logic.
- You can predict truthiness in Liquid, including the `nil` / `empty` / `blank` cases that trip people up.
- You can write loops with `forloop`, `limit`, `offset`, `cycle`, `break` and `continue`.
- You can split a page into snippets with `{% render %}`, pass data in, and document the snippet with LiquidDoc.
- You can format prices, images, dates and translations with the right filters, and do integer money maths safely.
- You can debug any object with `| json` and `shopify theme console`.

## Concepts

### Three building blocks
```liquid
{{ product.title }}                        {% # object: prints a value %}
{{ product.title | upcase }}               {% # filter: transforms a value %}
{% if product.available %}In stock{% endif %}   {% # tag: logic, prints nothing itself %}
```

- **Objects** hold data. Some are **global** (available everywhere): `shop`, `settings`, `request`, `routes`, `localization`, `cart`, `customer`, `template`, `all_products`, `collections`, and [`closest`](https://shopify.dev/docs/api/liquid/objects/closest). Others exist only on matching templates: `product` on product pages, `collection` on collection pages, `article`, `blog`, `page`, `search`.
- **Filters** take the value on their left and return a new one. They chain left to right.
- **Tags** do logic and assignment. `{{ }}` is output; `{% %}` is logic.

Liquid is read-only. It can't change data; it only reads it during the render.

### Types and truthiness
Liquid has strings, numbers, booleans, `nil`, arrays, and the special `empty` object. The rule that matters: **only `nil` and `false` are falsy.** Everything else is truthy, including an empty string `""`, the number `0`, and an empty array.

```liquid
{% if section.settings.heading %}      {% # true even when the heading is "" %}
{% if section.settings.heading != blank %}   {% # what you actually mean %}
```

- `blank` is true for `nil`, `false`, empty strings and empty arrays. **Use `!= blank` to test settings and text.**
- `empty` is what you get when you look up something that doesn't exist, such as `pages['no-such-page']` or `all_products['no-such-handle']`. Test with `== empty`.

Gotcha: there are no parentheses in Liquid conditions, and `and`/`or` evaluate **right to left**. Split complicated conditions into several `assign`s.

### Conditionals
```liquid
{% if product.compare_at_price > product.price %}
  On sale
{% elsif product.available == false %}
  Sold out
{% else %}
  {{ product.price | money }}
{% endif %}

{% unless product.tags contains 'gaming' %}Not a gaming product{% endunless %}

{% case collection.handle %}
  {% when 'gaming-chairs', 'gaming-desks' %}
    Built for long sessions.
  {% else %}
    Furniture for work and play.
{% endcase %}
```

`contains` works on strings (substring) and arrays of strings (membership).

### Loops
```liquid
{% for product in collection.products limit: 4 offset: 1 %}
  <li class="{% cycle 'odd', 'even' %}{% if forloop.first %} is-first{% endif %}">
    {{ forloop.index }} of {{ forloop.length }}: {{ product.title }}
  </li>
  {% if forloop.index == 3 %}{% break %}{% endif %}
{% else %}
  <li>No products yet.</li>
{% endfor %}
```

- `forloop` gives you `index` (from 1), `index0`, `rindex`, `rindex0`, `first`, `last`, `length`, and `parentloop` in nested loops.
- Parameters: `limit:`, `offset:`, `reversed`, and ranges such as `(1..5)`.
- `{% break %}` stops the loop; `{% continue %}` skips to the next item.
- `{% cycle %}` alternates values per iteration, handy for zebra rows.
- The `{% else %}` branch runs when the array is empty. Use it; empty collections are common on new stores.

### assign vs capture
```liquid
{% assign on_sale = false %}
{% assign chairs = collection.products | where: 'product_type', 'Chair' %}

{% capture heading %}{{ collection.title }} ({{ collection.products_count }}){% endcapture %}
```

`assign` stores the result of one expression (with filters). `capture` stores **everything rendered** between the tags as a string, which is how you build a string out of several pieces. Horizon uses `capture` to render child blocks into a variable, then hands them to a snippet ([sections/main-collection.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-collection.liquid), the `{% capture children %}` at line 61).

### Whitespace, comments and the `liquid` tag
Every tag leaves its line break in the HTML. Add a hyphen to trim whitespace on that side: `{%- if x -%}` or `{{- value -}}`.

```liquid
{% comment %}Longer notes. Liquid inside is parsed but not run.{% endcomment %}
{% # A one-line inline comment %}
```

The `{% liquid %}` tag lets you write many tags without delimiters, one per line. Use `echo` to print inside it, and `#` for comments. Skeleton's [snippets/meta-tags.liquid](../course-theme/snippets/meta-tags.liquid) is a good example:

```liquid
{%- liquid
  assign og_title = page_title | default: shop.name
  if request.page_type == 'product'
    assign og_type = 'product'
  endif
-%}
```

### Snippets and `render`
A **snippet** is a reusable partial in `snippets/`. You call it with `render`:

```liquid
{% render 'product-card', product: product, show_vendor: true %}
{% render 'product-card' for collection.products as product %}
{% render 'product-card' with collection.products.first as product %}
```

`render` has an **isolated scope**: the snippet sees only what you pass in, plus global objects. Variables you `assign` inside don't leak out, and variables from the caller don't leak in. That's deliberate: a snippet behaves the same wherever it's used, and Shopify can render it faster. With the `for … as` form, the snippet runs once per item and can read `forloop`.

Gotcha: `forloop` from the *caller's* loop isn't visible inside the snippet. Pass what you need (`position: forloop.index`).

`{% include %}` is the old way. It shares the caller's variables, it's deprecated, and Theme Check flags it (`DeprecatedTag`). You'll still see it in old themes; don't write it.

### LiquidDoc: documenting snippets and blocks
A `{% doc %}` tag at the top of a snippet or theme block declares its parameters. It isn't rendered. Skeleton's [snippets/image.liquid](../course-theme/snippets/image.liquid) and Horizon's [blocks/_product-card.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/_product-card.liquid) both use it.

```liquid
{% doc %}
  Renders a product card with a sale badge.

  @param {product} product - The product to show
  @param {boolean} [show_vendor] - Show the vendor line
  @example
  {% render 'product-card', product: product %}
{% enddoc %}
```

`@param {type} name - description`. Brackets make a parameter optional. Types can be `string`, `number`, `boolean`, `object`, or a Liquid object name such as `product` or `image` (as in Skeleton). The payoff is tooling: hover help and autocomplete in VS Code, and Theme Check warnings such as `MissingRenderSnippetArguments` ("Missing required argument 'product'") and `UnrecognizedRenderSnippetArguments` when a caller passes something the snippet doesn't declare. Sections don't support `{% doc %}`: Theme Check reports `UnsupportedDocTag` ("can only be used within a snippet or block").

### Filters you'll use every day
**Money.** Prices are integers in the currency's smallest unit: `49900` is $499.00.

```liquid
{{ product.price | money }}                  → $499.00   (store's "HTML without currency" format)
{{ product.price | money_with_currency }}    → $499.00 CAD
```

Gotcha: do money maths in integers. `divided_by` with an integer divisor rounds down, so multiply first: `{{ subtotal | times: 5 | divided_by: 100 }}` is 5% in cents. Never format, then calculate.

**Images.** `image_url` builds a CDN URL at the size you ask for; `image_tag` turns it into an `<img>` with `width`, `height` and a responsive `srcset`:

```liquid
{{ product.featured_image | image_url: width: 800 | image_tag: loading: 'lazy', alt: product.title }}
```

Skeleton wraps this in [snippets/image.liquid](../course-theme/snippets/image.liquid). If an image may be missing, test `!= blank` first, or print a placeholder with `{{ 'product-1' | placeholder_svg_tag }}`.

**Text and data.**

| Filter | Example | Result |
|---|---|---|
| `escape` | `{{ product.title \| escape }}` | HTML-safe text (use in attributes) |
| `default` | `{{ settings.tagline \| default: 'Work by day.' }}` | Fallback when blank |
| `append` | `{{ 'gaming-' \| append: collection.handle }}` | Concatenation |
| `handleize` | `{{ 'Sim Racing' \| handleize }}` | `sim-racing` |
| `date` | `{{ article.published_at \| date: '%B %d, %Y' }}` | `December 04, 2026` |
| `t` | `{{ 'cart.title' \| t }}` | Text from `locales/en.default.json` |
| `json` | `{{ product \| json }}` | JSON, quotes included |

**Arrays.**

```liquid
{% assign available = collection.products | where: 'available' %}
{% assign chair_titles = collection.products | where: 'product_type', 'Chair' | map: 'title' | sort %}
{{ chair_titles | join: ', ' }} ({{ chair_titles.size }})
{% assign total = 0 %}{% assign total = total | plus: 1 | times: 2 %}
```

`where` filters by a property (truthy, or equal to a value), `map` plucks one property, `sort` orders, `size` counts (also works as `.size`). `plus`, `minus`, `times`, `divided_by`, `modulo`, `at_most` and `at_least` do the arithmetic.

The `t` filter is how themes avoid hard-coded English. Skeleton's [sections/cart.liquid](../course-theme/sections/cart.liquid) uses `{{ 'cart.title' | t }}`, which reads `cart.title` from [locales/en.default.json](../course-theme/locales/en.default.json). Module 3 covers locale files.

### Pagination
Large arrays must be paginated. Wrap the loop:

```liquid
{% paginate collection.products by 12 %}
  {% for product in collection.products %} … {% endfor %}
  {{ paginate | default_pagination }}
{% endpaginate %}
```

Page size is 1 to 250. Skeleton's [sections/collection.liquid](../course-theme/sections/collection.liquid) does exactly this with 20.

### Debugging
Liquid has no debugger. Your tools:

```liquid
<pre>{{ product | json | escape }}</pre>
<script>console.log({{ cart | json }});</script>
```

`json` shows you the real shape of an object, which is faster than guessing from docs. (For products it omits variant inventory quantities on purpose.) Remove these before committing.

`shopify theme console --store branch-play-demo.myshopify.com --url /products/ergonomic-chair-pro` opens a Liquid REPL in the context of that page: type `product.variants.size` and see the answer. Add `--store-password` for a protected store.

## Read
- [Liquid basics](https://shopify.dev/docs/api/liquid/basics): types, truthy and falsy, `empty` vs `blank`, whitespace control. Read the truthiness table twice.
- [Liquid reference](https://shopify.dev/docs/api/liquid): the index of every object, tag and filter. Bookmark it.
- [for tag](https://shopify.dev/docs/api/liquid/tags/for): loop parameters and the `else` branch; follow the link to `forloop`.
- [render tag](https://shopify.dev/docs/api/liquid/tags/render): passing variables, `for` and `with`, and the scope rules.
- [LiquidDoc](https://shopify.dev/docs/storefronts/themes/tools/liquid-doc): `@param`, `@example`, and which Theme Check rules use them.
- [money filter](https://shopify.dev/docs/api/liquid/filters/money): which store setting controls the format; compare with `money_with_currency`.
- [image_url filter](https://shopify.dev/docs/api/liquid/filters/image_url): size, crop and format parameters; then `image_tag` from the same sidebar.
- [paginate tag](https://shopify.dev/docs/api/liquid/tags/paginate): which arrays can be paginated and the 250-per-page limit.

## Watch
- [Shopify Theme Development - Liquid Full Tutorial](https://www.youtube.com/watch?v=Oc9zCbsN5Q4) — Stacking Context - Shopify Development Tutorials, Nov 2023, ~132 min. Older than the rest of the course, but Liquid's core syntax hasn't changed. Watch by chapter: truthy and falsy (49:17), forloop and parameters (52:43–1:02:49), array filters (1:30:11), the `liquid` and `render` tags (2:01:57).
- [Horizon under the hood](https://www.youtube.com/watch?v=71ZgGb-gf5Y) — ShopifyDevs, Jul 2025, ~34 min. Shopify's own walkthrough of Horizon, including LiquidDoc. Watch for how `{% doc %}` feeds editor tooling.

## Exercises
All exercises use the sandbox. Stop the capstone preview, then run `shopify theme dev -e sandbox` from `course-theme/` (or the full command from Module 0) and open http://127.0.0.1:9293.

Before you start, give at least one product a sale: in the admin, set a **Compare-at price** higher than the price on Ergonomic Chair Pro.

### Warm-up (15–30 min)
1. Open `/collections/all` in the sandbox preview. In [sections/collection.liquid](../course-theme/sections/collection.liquid), temporarily add `<pre>{{ collection.products.first | json | escape }}</pre>` above the grid.
2. Find these keys in the output: `price`, `compare_at_price`, `available`, `featured_image`, `tags`, `handle`. Note which are integers.
3. Run `shopify theme console --store branch-play-demo.myshopify.com --url /collections/all` and evaluate `collection.products.size`, `collection.products.first.price | money` and `shop.currency`.
4. Remove the `<pre>` line.

**Done when:** you can say what `compare_at_price` is when a product isn't on sale, and why `price` is an integer.

### Build (1–3 h)
**A. Product card snippet**
1. Create `snippets/product-card.liquid` with a `{% doc %}` header: a required `product` param, optional `show_vendor` (boolean) and `position` (number).
2. Output the image (through the existing `image` snippet or `image_url | image_tag`), the escaped title linked to `product.url`, and the price.
3. Sale logic: if `compare_at_price` is greater than `price`, show the compare-at price struck through, the sale price, and a "Save N%" badge, with N as a whole number. Otherwise show the price. If `product.available` is false, show "Sold out" instead of the badge.
4. Handle a product with no image without an error.

**B. Collection loop with forloop styling**
1. In [sections/collection.liquid](../course-theme/sections/collection.liquid), replace the inline card markup with `{% render 'product-card', product: product, position: forloop.index %}` inside the existing paginated loop.
2. Use `cycle` for alternating card backgrounds, and mark the first card as "Featured" using `forloop.first`.
3. Add an `{% else %}` branch for an empty collection.

**C. Free shipping progress**
1. In [sections/cart.liquid](../course-theme/sections/cart.liquid), above the table, show: "You're $X away from free shipping" with a progress bar, or "You've unlocked free shipping" at or above the threshold. Use a threshold of $150 for now.
2. Show nothing when the cart is empty.

**D. Check it**
Run `shopify theme check --path course-theme`.

<details><summary>Hint</summary>

- Percentage off in integer maths: `compare_at_price | minus: price | times: 100 | divided_by: compare_at_price`.
- Threshold in cents: `assign threshold = 15000`. Remaining: `threshold | minus: cart.total_price`. Bar width: `cart.total_price | times: 100 | divided_by: threshold | at_most: 100`.
- `cart.item_count == 0` is the cleanest empty-cart test.
- The snippet can't see the section's `forloop`. That's why `position` is a parameter.
</details>

**Done when:** `/collections/all` shows cards with a struck-through price and "Save N%" on the sale product, alternating backgrounds and a "Featured" first card; the cart page message changes as you add items across $150; Theme Check reports no offenses.

### Stretch (optional)
1. **Capstone: setup price summary.** Create `snippets/setup-summary.liquid` that takes a comma-separated string of product handles (for example the Competitive PC setup: `ergonomic-chair-pro,tria-standing-desk,monitor-arm,cable-snake`) and renders: each product's title and price, the subtotal, "Setup saving (5%)", and the total. Render it from the hello-world section.
2. Skip handles that don't exist in the store (list them at the bottom as "Not in catalog yet") instead of erroring.
3. Make the free-shipping threshold a theme setting: add a `number` setting to [config/settings_schema.json](../course-theme/config/settings_schema.json) and read it with `settings.<id>`.

<details><summary>Hint</summary>

- `split: ','` turns the string into an array; `all_products[handle]` looks each one up (limit: 20 unique handles per page).
- A missing handle returns `empty`, so test `== empty`, then `continue`.
- Saving: `subtotal | times: 5 | divided_by: 100`. Total: `subtotal | minus: saving`. Format each with `money` only when printing.
</details>

**Done when:** the summary shows correct totals (check one by hand), missing handles are listed instead of breaking the page, and Theme Check still passes.

## Check yourself

1. A section setting `heading` is set to an empty string. What does `{% if section.settings.heading %}` do, and what should you write?
<details><summary>Answer</summary>It's true, because an empty string is truthy (only `nil` and `false` are falsy). Write `{% if section.settings.heading != blank %}`.</details>

2. What's the difference between `render` and `include`?
<details><summary>Answer</summary>`render` has an isolated scope: the snippet only sees variables passed to it plus globals, and its own variables don't leak out. `include` shared the caller's scope, made code hard to follow and slower, and is deprecated.</details>

3. Why is `{{ 49900 | divided_by: 100 | times: 5 }}` a bad way to compute 5%?
<details><summary>Answer</summary>`divided_by` with an integer rounds down, so you lose precision before multiplying, and you've also moved from cents to dollars. Keep everything in cents and multiply first: `times: 5 | divided_by: 100`.</details>

4. What does `{% liquid %}` give you, and what can't you do inside it?
<details><summary>Answer</summary>Many tags in one block without `{% %}` around each, which is easier to read for logic. Output needs `echo` instead of `{{ }}`, and there's no raw HTML inside it.</details>

5. You render a snippet inside a `for` loop and `forloop.index` is empty in the snippet. Why?
<details><summary>Answer</summary>Isolated scope. Pass it in (`position: forloop.index`), or use `{% render 'card' for products as product %}`, where the snippet gets its own `forloop`.</details>

6. How do you find out what fields an object has on a real store?
<details><summary>Answer</summary>Print it with `{{ object | json }}` (in a `<pre>` or `console.log`), or query it in `shopify theme console --url <page>`. Then confirm in the Liquid reference.</details>

7. What does LiquidDoc buy a team?
<details><summary>Answer</summary>Each snippet or block states its inputs. Editors show hover help and autocomplete, and Theme Check warns when a caller misses a required parameter or passes an unknown one, which catches breakage in review instead of in production.</details>

## In the capstone
- The setup price summary becomes the price panel of the setup builder: same integer maths, but the product list comes from a `setup` metaobject instead of a hard-coded string, and the real 5% discount is applied by the cart transform Function in Module 8.
- The product-card patterns (sale logic, `!= blank` guards, LiquidDoc) carry over to the gaming product cards, which add a `custom.tier` badge and `custom.play_style` labels.
- The free-shipping message pattern comes back on the Branch Play cart drawer, with the threshold as a theme setting.

## Proof for your portfolio
- [ ] Commit `snippets/product-card.liquid` (with LiquidDoc) and the updated `collection.liquid` and `cart.liquid`.
- [ ] Screenshot of `/collections/all` with a sale card and the cart page with the progress bar.
- [ ] Theme Check output with zero offenses.
- [ ] PROGRESS.md: one paragraph on a Liquid bug you hit (truthiness, scope or integer division) and how you found it.
