# Module 3: Theme architecture in depth

> **Time:** about 6 hours · **You'll build:** a merchant-editable "Shop by play style" section made of theme blocks, and an alternate `collection.gaming` template · **Prerequisites:** Module 1, Module 2

## Why this matters
Module 1 traced how a URL becomes a page. This module is about building the pieces so that merchants can rearrange them without a developer. On a Plus brand, the merchandising team launches campaigns in the theme editor every week. If your section has the right schema, presets and blocks, they ship a new landing page in an afternoon; if it doesn't, every change is a ticket. Horizon, Shopify's flagship theme, is built from theme blocks, so they're what you'll meet on any modern codebase.

## Learning goals
- You can explain what a layout does and why `content_for_header` and `content_for_layout` are required.
- You can choose between a JSON and a Liquid template, and create and assign an alternate template.
- You can write a section `{% schema %}` with settings, blocks, presets and `enabled_on`, and predict how it shows up in the theme editor.
- You can build theme blocks, nest them, make them private, and render static blocks with `{% content_for 'block' %}`.
- You can find the right setting input type and know where global settings, saved values and translations live.
- You can explain how app blocks and app embeds get into a theme without editing its code.

## Concepts

### The render tree
```
layout/theme.liquid
├─ {{ content_for_header }}        Shopify's scripts, app embeds, bundled {% stylesheet %}/{% javascript %}
├─ {% sections 'header-group' %}   section group  → sections/header-group.json → sections → blocks
├─ {{ content_for_layout }}        the template   → templates/collection.json  → sections → blocks → nested blocks
└─ {% sections 'footer-group' %}   section group
                                   (snippets can be rendered from any of these)
```

### Layouts
A layout is the HTML shell every page renders inside. Two objects are mandatory in `theme.liquid`; without them the CLI and code editor refuse to save the file:

- `{{ content_for_header }}` goes inside `<head>`. It injects Shopify's scripts, analytics, app embeds and your bundled block CSS/JS. Never parse or modify it (Theme Check: `ContentForHeaderModification`).
- `{{ content_for_layout }}` goes in `<body>`. It's where the template's output lands.

See Horizon's [layout/theme.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/layout/theme.liquid): `content_for_header` at line 31, header group at 41, `content_for_layout` at 145, footer group at 149. Skeleton's [layout/theme.liquid](../course-theme/layout/theme.liquid) is the same structure in 20 lines.

A theme can have other layouts. Skeleton's [templates/password.json](../course-theme/templates/password.json) sets `"layout": "password"` to use [layout/password.liquid](../course-theme/layout/password.liquid), which has no header or footer. A Liquid template can opt out entirely with `{% layout none %}`, as [templates/gift_card.liquid](../course-theme/templates/gift_card.liquid) does.

### JSON vs Liquid templates
A **JSON template** lists sections and their saved settings; it contains no markup. The theme editor reads and writes it, which is what makes the page editable. Its keys: `sections` (required, at least one), `order` (required), and optional `layout` and `wrapper`. Limits: 25 sections per template, 50 blocks per section.

A **Liquid template** is markup. It can't be customized in the editor. Use one only where JSON isn't supported: `gift_card`, `robots.txt` and a few text outputs. A template name can exist as JSON or Liquid, never both.

**Alternate templates** add a suffix: `templates/collection.gaming.json`. Then:

- **Assign it** in the admin: **Products → Collections → (collection) → Theme template**. The dropdown only lists templates that exist in the **live** theme.
- **Preview it** on any theme with `?view=gaming` (`/collections/all?view=gaming`).
- In Liquid, `template.suffix` is `gaming`.

### Sections and `{% schema %}`
A section is a `.liquid` file in `sections/` with one `{% schema %}` tag of JSON at the end. Read Horizon's [sections/main-collection.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-collection.liquid) from line 92 alongside this list:

| Key | What it does |
|---|---|
| `name` | Title in the editor. Often a `t:` translation key. |
| `tag` | Wrapper element: `article`, `aside`, `div` (default), `footer`, `header`, `section`. Horizon's header uses `"tag": "header"`. |
| `class` | Extra classes on the wrapper, next to `shopify-section`. |
| `limit` | How many times it can be added to one template or group (1 or 2). |
| `settings` | The section's inputs, read with `section.settings.<id>`. |
| `blocks` | Which blocks it accepts: `@theme`, `@app`, named theme blocks, or locally defined blocks. |
| `max_blocks` | Cap on blocks (50 is the hard limit). Static blocks don't count. |
| `presets` | Makes the section appear in **Add section**, with default settings and blocks. |
| `enabled_on` / `disabled_on` | Restrict by `templates` and/or `groups`. Use one or the other. Replaces the old `templates` key. |

`main-collection` has `"enabled_on": {"templates": ["collection"]}` and `"presets": []`: it belongs only on collection pages and is placed by the template, not picked from a list. Horizon's [sections/layered-slideshow.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/layered-slideshow.liquid) shows `max_blocks: 6` and `disabled_on` for the header and footer groups.

Gotcha: a section with no `presets` never appears in **Add section**. A section rendered statically with `{% section 'name' %}` shouldn't have presets.

### Section groups
A section group is a JSON file in `sections/` that holds a list of sections, so merchants can add, remove and reorder sections in the header or footer area. [sections/header-group.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/header-group.json) has `"type": "header"`, a `name`, `sections` and `order`, exactly like a template. Types are `header`, `footer`, `aside` or `custom.<name>`, up to 25 sections each. The layout renders it with `{% sections 'header-group' %}` (plural). Skeleton has the same pair: [sections/header-group.json](../course-theme/sections/header-group.json) and [sections/footer-group.json](../course-theme/sections/footer-group.json).

### Blocks: two kinds
**Section-defined blocks** are declared inside one section's schema and rendered with `{% for block in section.blocks %}`. They can't be reused or nested. Older themes such as Dawn use them.

**Theme blocks** are their own files in `blocks/`. Any section that accepts them can use them, and they can contain other blocks. A section uses one model or the other, not both (it can still accept `@app` alongside local blocks).

A theme block, from Skeleton's [blocks/text.liquid](../course-theme/blocks/text.liquid):

```liquid
<div class="text {{ block.settings.text_style }}" style="--text-align: {{ block.settings.alignment }}" {{ block.shopify_attributes }}>
  {{ block.settings.text }}
</div>

{% schema %}
{
  "name": "t:general.text",
  "settings": [ { "type": "text", "id": "text", "label": "t:labels.text", "default": "Text" } ],
  "presets": [{ "name": "t:general.text" }]
}
{% endschema %}
```

A section or block renders its children with `{% content_for 'blocks' %}`. Skeleton's [sections/custom-section.liquid](../course-theme/sections/custom-section.liquid) accepts every theme block:

```json
"blocks": [{ "type": "@theme" }]
```

Block schemas have `name`, `settings`, `blocks`, `presets`, `tag` and `class`. A block shows up in the block picker only if it has `presets`. `block.shopify_attributes` marks the element for the editor. Horizon's [blocks/text.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/text.liquid) sets `"tag": null` to drop the default `<div>` wrapper, so its snippet must print `{{ block.shopify_attributes }}` itself.

**Nesting.** A block with its own `"blocks"` key and `{% content_for 'blocks' %}` becomes a container. Skeleton's [blocks/group.liquid](../course-theme/blocks/group.liquid) is a row/column wrapper that accepts `@theme`. Nesting goes up to 8 levels below the section.

**Targeting and private blocks.** Instead of `@theme`, a schema can list specific types: `"blocks": [{"type": "slide"}]`. A block file whose name starts with an underscore (`blocks/_slide.liquid`) is **private**: it never appears for sections that accept `@theme`, and must be named explicitly (`{"type": "_slide"}`). Horizon uses this heavily: the header group's `_announcement`, `_header-logo` and `_header-menu` are private, and [sections/_blocks.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/_blocks.liquid) accepts `@theme`, `@app` and, explicitly, `_divider`.

### Static blocks
When a block must always be in a fixed place but still have editable settings, render it directly:

```liquid
{% content_for 'block', type: 'filters', id: 'filters', results: collection %}
```

That's a shortened version of Horizon's [sections/main-collection.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-collection.liquid) at line 47. At line 70 it renders the private `_product-card` block **inside the product loop**, passing each product as `closest.product: product`, which the card reads in [blocks/_product-card.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/_product-card.liquid). Rules:

- `id` is required, set by you, unique within its parent.
- Merchants can edit its settings but can't move, remove or duplicate it.
- Unlike dynamic blocks, static blocks can be rendered conditionally or in a loop, and can receive extra arguments.
- In JSON they carry `"static": true` and are left out of `block_order`. Look at `filters` and `product-card` in Horizon's [templates/collection.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/templates/collection.json) (lines 103 and 124). In a preset, give them `id` and `"static": true`.

The `filters` block's `filter_style` setting ([blocks/filters.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/filters.liquid), line 1317) is how a merchant moves filters from a horizontal bar to a sidebar without code: it's a `select` with `visible_if` so it only appears when filtering is on.

### Settings
**Where they live.**

- `config/settings_schema.json`: global theme settings (colours, typography, layout), read anywhere as `settings.<id>`. See Skeleton's [config/settings_schema.json](../course-theme/config/settings_schema.json).
- Section and block schemas: read as `section.settings.<id>` and `block.settings.<id>`.
- `config/settings_data.json`: the **saved values** of global settings, written by the theme editor (`current` plus up to five theme `presets`, max 1.5 MB). Treat it as merchant-owned (Module 0, editor drift).

**Input types.** Every setting has `type`, `id`, `label`, and optionally `default` and `info`. Basic types: `checkbox`, `number`, `radio`, `range`, `select`, `text`, `textarea`. Specialized types: `article`, `article_list`, `blog`, `collection`, `collection_list`, `color`, `color_background`, `color_palette`, `color_scheme`, `color_scheme_group`, `font_picker`, `html`, `image_picker`, `inline_richtext`, `link_list`, `liquid`, `metaobject`, `metaobject_list`, `page`, `product`, `product_list`, `richtext`, `text_alignment`, `url`, `video`, `video_url`. Sidebar types `header` and `paragraph` only organise the panel.

**`visible_if`** shows a setting only when an expression is true, as in Skeleton's [blocks/group.liquid](../course-theme/blocks/group.liquid):

```json
"visible_if": "{{ block.settings.layout_direction == 'group--vertical' }}"
```

**Dynamic sources.** In JSON templates, many setting values can be Liquid pointing at data: Horizon's collection template stores `"text": "<h1>{{ closest.collection.title }}</h1>"`. That's how one template serves every collection.

Gotcha: any setting without a default can be an empty string. Guard with `!= blank` (Module 2).

### Locales
Two kinds of translation file in `locales/`:

- **Storefront** text: `en.default.json`, read with the `t` filter: `{{ 'cart.title' | t }}`.
- **Editor** text: `en.default.schema.json`, referenced from schemas as `"name": "t:general.text"`. Skeleton's whole schema UI is translated this way.

Horizon ships 83 locale files. Theme Check's `TranslationKeyExists` and `ValidSchemaTranslations` catch missing keys.

### Assets, `{% stylesheet %}` and `{% javascript %}`
Files in `assets/` are served from Shopify's CDN: `{{ 'critical.css' | asset_url | stylesheet_tag: preload: true }}` (Skeleton's layout) or `asset_url` with `script_tag` or a `<script type="module">`.

Component CSS and JS can live inside the section, block or snippet:

- One `{% stylesheet %}` and one `{% javascript %}` per file.
- **No Liquid inside them.** For per-instance values, use CSS variables in an inline `style` (Skeleton's text block sets `--text-align`) or data attributes read by JS.
- Shopify bundles all `{% stylesheet %}` content into one file (subset to what the page uses) and the JS into deferred bundles, both loaded through `content_for_header`.

### App blocks and app embeds
Apps add UI through **theme app extensions**, without editing theme files:

- **App blocks** go inside sections. A section opts in with `{"type": "@app"}` in its `blocks` and renders them with `{% content_for 'blocks' %}`. Horizon's [sections/_blocks.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/_blocks.liquid) and `collection-list`, `footer` and `main-blog-post` sections accept them. `@app` can't take a `limit`.
- **App embeds** (chat widgets, review stars scripts, cookie banners) aren't placed in sections. Merchants switch them on under **Theme settings → App embeds**, and Shopify injects them before `</head>` or `</body>`. They need nothing from the theme.


## Read
- [Layouts](https://shopify.dev/docs/storefronts/themes/architecture/layouts): the required objects and how templates choose a layout.
- [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates): the schema, the limits, and which templates must stay Liquid. Then [Alternate templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/alternate-templates).
- [Section schema](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema): every key, with `presets` and `enabled_on` in detail.
- [Section groups](https://shopify.dev/docs/storefronts/themes/architecture/section-groups): file format, types and limits.
- [Theme blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks): structure, presets, nesting. Then [block targeting](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks/targeting) for private blocks.
- [Static blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks/static-blocks): `content_for 'block'`, IDs, and passing data.
- [Input settings](https://shopify.dev/docs/storefronts/themes/architecture/settings/input-settings): every setting type and its extra attributes.
- [JavaScript and stylesheet tags](https://shopify.dev/docs/storefronts/themes/best-practices/javascript-and-stylesheet-tags): how bundling works and when to use `assets/` instead.

## Watch
- [Understanding Shopify Theme Blocks || Shopify Academy](https://www.youtube.com/watch?v=7w5iyvXdzWU) — ShopifyDevs, Aug 2025, ~12 min. Why theme blocks replaced section blocks, seen from the theme editor. Watch for nesting.
- [How to use Shopify Theme Blocks: Full beginners guide || Shopify Academy](https://www.youtube.com/watch?v=0_lDRHL9Wmk) — ShopifyDevs, Aug 2025, ~14 min. Builds a block backed by a product metafield, end to end. Close to what Branch Play does with `custom.play_style`.
- [Horizon under the hood](https://www.youtube.com/watch?v=71ZgGb-gf5Y) — ShopifyDevs, Jul 2025, ~34 min. How Horizon composes sections from blocks, plus conditional settings (`visible_if`). Watch with [branch-theme/](https://github.com/Shopify/horizon/tree/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/) open.

## Exercises
Work in the sandbox. Stop the capstone preview, then start the sandbox with editor sync so placements you make in the theme editor come back to your files:
`shopify theme dev -e sandbox --theme-editor-sync` (from `course-theme/`).

### Warm-up (15–30 min)
Open Horizon and answer in PROGRESS.md:
1. In [templates/collection.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/templates/collection.json), which blocks are static, and which are dynamic? How can you tell?
2. In [sections/header-group.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/header-group.json), list the block types that start with `_`. Could a merchant add `_header-logo` to a "Custom section"? Why not?
3. Why does [sections/main-collection.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-collection.liquid) have an empty `presets` array?
4. Find one setting with `visible_if` in [blocks/filters.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/filters.liquid) and explain what the merchant sees.

**Done when:** each answer cites a file and line number.

### Build (1–3 h)
**A. The tile block.** Create `blocks/play-style-tile.liquid`: a linked tile with an `image_picker` (`image`), a `text` heading (`heading`), and a `url` (`link`). Show a placeholder when no image is set. Give it a preset and `{{ block.shopify_attributes }}`.

**B. The section.** Create `sections/play-styles.liquid`:
1. A `heading` setting, rendered only when not blank.
2. A grid that renders its blocks with `{% content_for 'blocks' %}`, styled in a `{% stylesheet %}` (CSS grid, 3 columns on desktop, 1 on mobile).
3. Schema: `"tag": "section"`, accept **only** `play-style-tile` blocks, `max_blocks: 6`, `enabled_on` the `index` and `collection` templates.
4. A preset named "Shop by play style" that comes with three tiles: Competitive PC, Console and couch-to-desk, Sim racing.

**C. Place it like a merchant.** Open the theme editor link printed by `theme dev`. On the home page, **Add section → Shop by play style**, set an image and link on one tile, and save. Check that your local `templates/index.json` now contains the section and its blocks.

**D. The alternate template.** Create `templates/collection.gaming.json` with your `play-styles` section above the existing `collection` section. Open `/collections/all?view=gaming` and confirm the tiles appear above the grid only with `?view=gaming`. Print `{{ template.suffix }}` somewhere temporarily to see it.

**E. Ship it.** Run `shopify theme check --path course-theme`, then commit.

<details><summary>Hint</summary>

- Accepting one type: `"blocks": [{ "type": "play-style-tile" }]`.
- Preset with blocks: `"presets": [{ "name": "…", "blocks": [ { "type": "play-style-tile", "settings": { "heading": "Competitive PC" } }, … ] }]`.
- Image: `block.settings.image | image_url: width: 600 | image_tag: loading: 'lazy'`; placeholder: `{{ 'lifestyle-1' | placeholder_svg_tag }}`.
- If the section isn't in **Add section**, check: does it have `presets`, and does `enabled_on` include the template you're on?
- If `index.json` didn't change locally, `theme dev` wasn't started with `--theme-editor-sync`.
- The admin's Theme template dropdown won't list `gaming` yet: it only shows templates from the live theme. That's why you preview with `?view=`.
</details>

**Done when:** "Shop by play style" appears in the editor's **Add section** list with three tiles; the home page shows it; `templates/index.json` in Git contains it; `/collections/all?view=gaming` shows the tiles above the products; Theme Check reports no offenses.

### Stretch (optional)
1. **Nested block.** Create a private `blocks/_tile-badge.liquid` (a small label such as "New" or "SEGA collab"). Let the tile accept it and render children with `{% content_for 'blocks' %}`. Confirm you can add a badge inside a tile in the editor, but not as a standalone block in the Custom section.
2. **Static block.** Render a `text` block as a static footnote under the grid with `{% content_for 'block', type: 'text', id: 'footnote' %}`. Check the editor lets you edit its text but not remove it.
3. **Translate the schema.** Move your section's and tile's labels to `t:` keys in [locales/en.default.schema.json](../course-theme/locales/en.default.schema.json).

**Done when:** the badge nests only inside tiles, the footnote is editable but fixed, and Theme Check still passes.

## Check yourself

1. What's the difference between `{% sections 'header-group' %}` and `{% section 'header' %}`?
<details><summary>Answer</summary>`sections` renders a section group from a JSON file, so merchants can add, remove and reorder sections in it. `section` renders one section statically: it's always there, and it shouldn't have presets.</details>

2. A merchant says your new section doesn't appear in **Add section** on product pages. Name two causes.
<details><summary>Answer</summary>No `presets` in its schema, or `enabled_on`/`disabled_on` excludes the product template. (Also possible: the template is a Liquid template, which the editor can't customize.)</details>

3. Theme blocks vs section-defined blocks: when would you still use section-defined blocks?
<details><summary>Answer</summary>Rarely in new work: when a block only makes sense in one section and you're extending an older theme that already uses them (a section can't mix local blocks with theme blocks). Theme blocks are reusable across sections and can nest, so they're the default.</details>

4. What makes a block "private", and why would Horizon do it?
<details><summary>Answer</summary>A filename starting with `_`. It's hidden from `@theme` pickers and must be named explicitly in a schema. Horizon uses it for pieces that only make sense in one parent (`_header-logo`, `_product-card-gallery`), so merchants can't drop them in nonsense places.</details>

5. When do you use a static block instead of a dynamic one?
<details><summary>Answer</summary>When the block must always exist in a fixed position, or must render in a loop or conditionally, but merchants should still edit its settings. Example: Horizon's filters and product card in `main-collection`.</details>

6. Why can't you write `{{ section.settings.color }}` inside `{% stylesheet %}`, and what do you do instead?
<details><summary>Answer</summary>The tag's content is bundled once for the whole theme, not rendered per instance, and Liquid isn't processed there. Put the value on the element as a CSS variable (`style="--tile-color: {{ … }}"`) and use `var(--tile-color)` in the stylesheet.</details>

7. How does a reviews app put stars on your product page without editing your theme?
<details><summary>Answer</summary>As an app block (if the product section accepts `@app`, the merchant places it in the editor) or as an app embed (switched on in Theme settings → App embeds and injected before `</head>`/`</body>`). Both come from the app's theme app extension.</details>

## In the capstone
- The "Shop by play style" section moves to Horizon as theme blocks reading `custom.play_style`, on the `all-gaming` landing page.
- `collection.gaming.json` is added to [branch-theme/templates/](https://github.com/Shopify/horizon/tree/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/templates) and assigned to the four gaming collections once that theme is live on the dev store.
- The setup builder and chair fit check are sections with static blocks, so merchandisers can edit copy without breaking the logic.
- The SEGA collab badge is a nested private block, the pattern from the stretch.

## Proof for your portfolio
- [ ] Commit `sections/play-styles.liquid`, `blocks/play-style-tile.liquid`, `templates/collection.gaming.json` and the editor-synced `templates/index.json`.
- [ ] Screenshot of the theme editor's **Add section** list showing "Shop by play style", and of `/collections/all?view=gaming`.
- [ ] Theme Check output with zero offenses.
- [ ] PROGRESS.md: your warm-up answers with file and line references, and two sentences on why you chose theme blocks over section blocks.
