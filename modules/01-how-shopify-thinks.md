# Module 1: How Shopify thinks

> **Time:** about 1.5 hours · **You'll build:** your first product, and a homepage change made straight in a JSON template · **Prerequisites:** Module 0

## Why this matters
Every later module assumes one mental model: data lives in the admin, presentation lives in the theme, and a URL becomes a page through templates, sections and blocks. Teams that get this right let merchandisers change a category without a developer. Teams that get it wrong hard-code pages and become the bottleneck.

## Learning goals
- You can name what each main admin area owns, and where Branch Play's data will live.
- You can explain products, options and variants, manual vs smart collections, metafields, metaobjects and menus.
- You can trace a URL such as `/collections/gaming-chairs` through template → sections → blocks → snippets → layout, in real files.
- You can say what a JSON template is, and why the theme editor rewrites it.
- You can explain how a theme repo drifts from a live store, and how teams prevent it.

## Concepts

### The admin: who owns what
Open https://admin.shopify.com/store/branch-play-demo and click through these. Don't change anything yet; just notice what each area owns.

| Admin area | What lives there | Why it matters for Branch Play |
|---|---|---|
| **Products** | Products, their options and variants, prices, inventory, images | The 22 live and 8 proposed products go here (Module 5 / capstone) |
| **Products → Collections** | Groups of products, picked by hand or built from rules | `gaming-chairs` and the rest (Module 6) |
| **Content → Menus** | Navigation menus, nested up to three levels | The Gaming mega menu |
| **Content → Metaobjects** | Your own content types | A "setup" (name, products, discount) |
| **Settings → Custom data** | Definitions for metafields: extra fields on products, collections and more | `play_style`, `fits_desks`, `tier`… |
| **Online Store → Themes** | Themes: live, unpublished, development | Where you open the theme editor |
| **Online Store → Preferences** | Store title, meta description, social image, password | SEO basics and the storefront password |
| **Settings → Plan** | Should show a development store on Plus, with no trial countdown | Confirms you're on the free dev store |

If your admin shows another language, switch it to English (avatar menu → your account → language) so it matches the docs.

### The data model
1. **Product → options → variants.** A product has options such as Colour and Size. Each combination is a **variant**, with its own price, SKU, stock and image. *"Ergonomic Chair Pro" is the product; Black / Standard is a variant.*
2. **Collections.** A *manual* collection is a hand-picked list. A *smart* collection is a set of rules ("type is Chair AND tag contains gaming"), so matching products drop in on their own. *Branch Play uses rules, so nobody maintains lists.*
3. **Metafields.** Typed extra fields you define once and fill on every product: text, number, list, reference to another product, JSON and so on. Liquid reads them, filters can use them, and collection rules can test some of them. *This is where `play_style` and `fits_desks` live: the core of the category design.*
4. **Metaobjects.** A whole new kind of thing, not just a field: a "Setup" with a name, a list of products and a discount. Merchants edit entries in the admin. *Branch Play's four setups.*
5. **Menus.** Plain lists of links. The theme decides how to draw them: a dropdown, a mega menu, a mobile drawer.

**The design rule behind it all:** data in the admin, presentation in the theme. If changing the category needs a developer, the design is wrong.

### How a URL becomes a page
Here's `/collections/gaming-chairs`, traced through the real Horizon files in the capstone theme:

```
/collections/gaming-chairs
  │
  ├─ 1. Shopify finds the collection "gaming-chairs" and exposes it as the `collection` object.
  │
  ├─ 2. It picks a TEMPLATE: templates/collection.json
  │      (or templates/collection.<suffix>.json if the collection is assigned another one)
  │
  ├─ 3. The template lists SECTIONS, in "order":
  │      "section" → sections/section.liquid          (the heading area)
  │      "main"    → sections/main-collection.liquid  (the product grid)
  │
  ├─ 4. Each section holds BLOCKS, with their settings saved in the JSON:
  │      section → blocks/text.liquid × 2   ("{{ closest.collection.title }}", description)
  │      main    → blocks/filters.liquid, blocks/_product-card.liquid
  │
  ├─ 5. Blocks and sections render SNIPPETS (snippets/*.liquid) for shared pieces.
  │
  └─ 6. The result goes into the LAYOUT: layout/theme.liquid
         line 41   {% sections 'header-group' %}   ← header, from sections/header-group.json
         line 145  {{ content_for_layout }}        ← everything above
         line 149  {% sections 'footer-group' %}   ← footer
```

Open these as you read:
- [templates/collection.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/templates/collection.json): no HTML at all, just which sections, in what order, with their saved settings. **The theme editor writes this file**, which is why its header warns that it may be overwritten.
- [sections/main-collection.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-collection.liquid): HTML and Liquid on top, then a `{% schema %}` at line 92. The schema declares the settings the editor shows (layout type, card size…) and where the section is allowed (`"enabled_on": {"templates": ["collection"]}`).
- [blocks/text.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/text.liquid): a theme block. It renders a snippet, then declares its own settings.

**Three ideas to take away**
1. **JSON templates say what goes on the page. Liquid sections and blocks say how it looks.** Merchants change the first in the editor; developers change the second in code.
2. **Template suffixes give one resource its own layout.** `templates/collection.gaming.json`, assigned to the gaming collections in the admin, gives only those collections the play-style landing layout.
3. **Liquid is read-only.** It reads store data (`collection.products`, `product.metafields.custom.play_style`) and prints HTML. It can't change anything; changes go through the cart API, forms or apps.

### Drift: when the repo and the store disagree
When a merchant edits the **live** theme in the editor, the JSON files on the store change and your Git copy doesn't. Ship an old copy from Git and you silently undo their work. Teams prevent it with `shopify theme pull` before working, or with Shopify's GitHub integration, which commits editor changes back to the connected branch.

Gotcha: the "Development" theme that `shopify theme dev` creates is yours alone. Editor changes made there don't come back to your files unless you run with `--theme-editor-sync`.

## Read
- [Theme architecture](https://shopify.dev/docs/storefronts/themes/architecture): the map of folders and file types.
- [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates): what's in a template and how suffixes work.
- [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections): schema, settings and where sections may appear.
- [Theme blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks): reusable blocks that live in `blocks/`.
- [Metafields](https://help.shopify.com/en/manual/custom-data/metafields) and [Metaobjects](https://help.shopify.com/en/manual/custom-data/metaobjects): the merchant's view of custom data.
- [Manage themes with GitHub](https://help.shopify.com/en/manual/online-store/themes/managing-themes/github): how two-way sync works.

## Watch
- [Shopify Theme Development - Liquid Theme Architecture](https://www.youtube.com/watch?v=pYWxm3SUhts) — Stacking Context, Dec 2023, ~75 min. A slow, thorough walk through every folder of a theme. It predates theme blocks, so treat its block examples as the older section-defined kind; Module 3 covers the current model.
- [Shopify Metaobjects Explained: Structured Content for Products (Beginner Guide)](https://www.youtube.com/watch?v=k4DiYjfjCGY) — Next-Cart, Jan 2026, ~8 min. Quick picture of metafields vs metaobjects from the admin side.

## Exercises

### Warm-up: the admin tour (15 min)
1. Visit every area in the table above on `branch-play-demo`.
2. In **Settings → Plan**, confirm it's a development store on Plus.
3. In **Online Store → Themes**, find the three themes and say out loud what each role means.

**Done when:** you can say, without looking, which admin area you'd open to add a new "play style" value to every chair.

<details><summary>Hint</summary>Values for a field on every product are a metafield definition, so it's Settings → Custom data → Products. Filling the values in is then Products (or the bulk editor).</details>

### Build 1: change the page from the JSON (15 min)
1. Start the capstone preview: `shopify theme dev` in your Horizon folder (`branch-theme/`).
2. Open [templates/index.json](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/templates/index.json) and find line 19: `"text": "<p>Browse our latest products</p>"`.
3. Change it to `"text": "<p>Work by day. Play by night.</p>"` and save.
4. Watch http://127.0.0.1:9292 update by itself within a second or two.
5. Revert the change with `git checkout templates/index.json` (the capstone will set this properly later).

**Done when:** you saw the heading change without touching any Liquid, and you can explain why that worked.

### Build 2: make one real product (15 min)
1. **Products → Add product.** Title `Ergonomic Chair Pro`, price `499`.
2. Under **Variants**, add an option **Colour** with values `Black` and `Cream`.
3. Set the Cream variant's price to `519`.
4. Save, then reload the preview. The homepage product list now shows your chair instead of a placeholder.

**Done when:** your chair appears on the storefront with both colours, and you changed no theme code to get there.

<details><summary>Hint</summary>If it doesn't appear, check the product's status is Active and that it's available on the Online Store sales channel (Publishing panel on the product page).</details>

### Stretch: read a schema (20 min)
Open [sections/main-collection.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/main-collection.liquid) from line 92 and list every setting the merchant can change. Then open the theme editor on the Branch Play theme, go to a collection page, and find each one in the sidebar.

**Done when:** you've matched at least five schema settings to their controls in the editor.

## Check yourself

1. What happens, step by step, when someone opens `/collections/gaming-chairs`?
   <details><summary>Answer</summary>Shopify loads the collection into the `collection` object and picks its template (collection.json, or a suffixed one assigned to that collection). The JSON template lists sections in order with their saved settings and blocks. Each section's Liquid renders its blocks, which render snippets. The output is placed into layout/theme.liquid at `content_for_layout`, between the header and footer section groups.</details>
2. Branch's merchandising team wants the collection filters above the products instead of beside them. Where do you make that change?
   <details><summary>Answer</summary>Nowhere in code. In Horizon the filters block has a `filter_style` setting (horizontal or vertical). A merchandiser changes it in the theme editor, and the choice is saved in templates/collection.json. If no setting existed, you'd add one to the block's schema, so next time it's their call.</details>
3. What's the difference between a product option and a variant?
   <details><summary>Answer</summary>An option is a dimension (Colour); its values are Black and Cream. A variant is one purchasable combination of option values, with its own price, SKU, inventory and image.</details>
4. When would you use a metaobject instead of a metafield?
   <details><summary>Answer</summary>A metafield adds a field to something that already exists (a product's play style). A metaobject is a new kind of thing with its own fields and entries (a "Setup" with a name, products and discount), which other resources can reference.</details>
5. Why might a deploy from Git undo a merchant's work, and how do you prevent it?
   <details><summary>Answer</summary>The theme editor writes JSON templates and settings_data.json on the live store. If you push an older copy from Git, those edits are overwritten. Pull before working, or use the GitHub integration so editor changes are committed back to the branch.</details>
6. Why is "data in the admin, presentation in the theme" worth defending in a Product Builder role?
   <details><summary>Answer</summary>It keeps merchandisers independent: adding a product or changing a category is a data change, not a ticket. That means faster launches and fewer developer bottlenecks, and the team spends developer time on new capabilities instead.</details>

## In the capstone
- [Capstone](../capstone.md) Stage 1 is this module; Stages 3–4 apply the data model (metafields, smart collections, menus).
- The gaming collections get their own template suffix, `collection.gaming.json`.
- Every Branch Play section is built so merchandisers can rearrange it in the editor, per the design rule above.

## Proof for your portfolio
- [ ] A dated entry in PROGRESS.md: what you traced, and one thing that surprised you.
- [ ] A screenshot of your first product on the storefront, next to its admin page.
- [ ] Your written answer to Check yourself question 1, in your own words.
