# Capstone: Branch Play

Build a complete gaming category for a furniture brand on Shopify Plus: product data, collections, navigation, merchant-editable sections, a setup builder, bundle pricing, analytics, and a measured speed and SEO pass.

> **About the concept.** Branch Play is an unofficial concept, written as a learning project. It isn't affiliated with or endorsed by Branch Furniture. The store is a password-protected development store, and nothing from it is sold.

The concept was first worked out as a quick prototype (a small Next.js app, kept private): which products to sell, how to organise them by play style, four ready-made setups, a chair fit check and a growth plan. The capstone rebuilds it the way a Shopify Plus team would ship it: on [Horizon 4.5.0](https://github.com/Shopify/horizon/tree/c531fd5bb8904e7f871c308b15c64a7cb0de8e20) and a free Plus development store.

## The catalog

| Group | Products | Drives |
|---|---|---|
| Chairs | Ergonomic Chair Pro (and a licensed SEGA Edition), Ergonomic Chair, Ergonomic Chair Lite, Multitask Chair | Fit ranges (height, weight) for the fit check |
| Desks | Daily, Duo, Tria, Four Leg, L-Standing | Each is a `desk` metaobject entry, so "works with my desk" can filter |
| Setup gear | Monitor arm and stand, riser shelf, cable tray and organisers, desk mat, footrest, chair mat… | Gear type and play style for filters |
| Proposed | Under-desk PC mount, controller dock, light bar, sim-racing wheel stand… | New products the category would add |
| Setups | Four bundles of chair + desk + gear | A `setup` metaobject: name, products, discount |

22 existing products and 8 proposed ones. Three more candidates are deliberately left out: deciding what *not* to sell is part of the exercise.

## Stages

Each stage has a check that must pass before moving on.

| Stage | Uses modules | What gets built |
|---|---|---|
| [0 Accounts and tools](#stage-0-accounts-and-tools) | 0 | Dev store, CLI, theme in Git |
| [1 How Shopify thinks](#stage-1-how-shopify-thinks) | 1 | The mental model |
| [2 Start the theme](#stage-2-start-the-theme) | 0, 3 | Horizon running locally, pushed unpublished |
| [3 Catalog data](#stage-3-catalog-data) | 5 | Metafield and metaobject definitions, product import |
| [4 Collections, menu, filters](#stage-4-collections-menu-and-filters) | 6 | Smart collections, a Gaming mega menu, Search & Discovery filters |
| [5 Build the sections](#stage-5-build-the-sections) | 2, 3, 4, 7 | Hero, shop-by tiles, setups, setup builder, fit check, spotlight, FAQ |
| [6 Bundle pricing](#stage-6-bundle-pricing) | 8 | Bundles app, then a custom Function |
| [7 Analytics](#stage-7-analytics) | 9 | A custom pixel receiving the theme's events |
| [8 Speed and SEO](#stage-8-speed-and-seo) | 10 | Lighthouse 90+ on mobile, structured data, before/after numbers |
| [9 Case-study pages](#stage-9-case-study-pages) | 3 | Assortment, growth plan and reasoning, as Shopify pages |
| [10 Demo-ready](#stage-10-demo-ready) | 11 | Published on the dev store, a 5-minute demo script |

About 4–6 working sessions. Stages 0–4 give a working category with real data. Stage 5 is the showpiece. Stages 6–10 are what make it Shopify Plus work rather than a theme tweak. Progress is logged in [PROGRESS.md](PROGRESS.md).

### Stage 0: Accounts and tools
- [x] A free Dev Dashboard account, and a **development store** on the Plus plan (`shopify store create dev --plan plus`). Not the admin's "Create new store" button: that starts a paid merchant trial.
- [x] Shopify CLI installed (`shopify version`).
- [x] Storefront password noted. `shopify theme dev` asks for it, not your Shopify login.

**Done when:** ✅ `shopify theme list --store <store>` shows the store's themes.

### Stage 1: How Shopify thinks
Module 1, start to finish.

**Done when:** you can explain, without notes, how `/collections/gaming-chairs` ends up on screen.

### Stage 2: Start the theme
- [x] Clone Horizon into `branch-theme/`, keeping Shopify's repo as the `upstream` remote.
- [x] `shopify theme dev --store <store>`: a local preview with hot reload, on the store's real data.
- [x] Theme Check baseline on stock Horizon: 50 warnings, 0 errors.
- [ ] Change one section setting in the theme editor and watch the JSON template change in Git.

**Done when:** ✅ the preview runs locally, and `shopify theme push --unpublished` creates a "Branch Play" theme in the admin.

### Stage 3: Catalog data
Product metafields under **Settings → Custom data → Products**:

| Key | Type | Used for |
|---|---|---|
| `custom.play_style` | List of single-line text, 5 fixed values | Play-style filter and collections |
| `custom.fits_desks` | List of metaobject references → `desk` | "Works with my desk" filter and collection rules, "complete the setup" links |
| `custom.tier` | Single-line text (good / better / best) | Price ladder and default sort |
| `custom.sourcing` | Single-line text (own / curated / licensed) | Badges, merchandising rules |
| `custom.gear_type` | Single-line text | Setup-gear filter |
| `custom.fit_ranges` | JSON | Fit check (height and weight ranges) |

- [ ] A `desk` metaobject definition, with one entry per desk.
- [ ] Products imported from CSV, with the metafield columns the CSV supports.
- [ ] What CSV can't carry (list-of-text, JSON, references) filled by a script using `metafieldsSet`, then spot-checked in the bulk editor.

**Design note:** a list of *product* references can't be a filter or a collection condition. Pointing `fits_desks` at a `desk` metaobject keeps one field for filtering, rules and cross-sell links (Module 6 explains why).

**Done when:** every product shows its metafields in the admin, and the three "no" products are left out.

### Stage 4: Collections, menu and filters
- [ ] Smart collections `all-gaming`, `gaming-chairs`, `gaming-desks` and `gaming-setup-gear`, built from metafield conditions, not hand-picked.
- [ ] A **Gaming** menu: shop by category, shop by play style, complete setups, help me choose. Rendered as a four-column mega menu in Horizon's header.
- [ ] Search & Discovery filters for play style, gear type, "works with my desk" and price.
- [ ] Menu links such as `?filter.p.m.custom.play_style=console` land with the filter already on.

**Done when:** you can go from the Gaming menu to "Console" and see the filtered list, with the right count, on a phone.

### Stage 5: Build the sections
One section per session, each added and configured in the theme editor afterwards.
- [ ] **Day/night hero:** two images, a toggle, calls to action.
- [ ] **Shop-by tiles:** categories and play styles as blocks the merchant can reorder.
- [ ] **Setups:** read from the `setup` metaobject.
- [ ] **Setup builder:** chair, design, desk and add-ons, a shareable link, and the whole setup added to the cart in one call.
- [ ] **Fit check:** height, weight and posture give a chair recommendation from `fit_ranges`.
- [ ] **Licensed-design spotlight:** the SEGA Edition designs and their prices.
- [ ] **FAQ.**

**Done when:** a Gaming landing page is assembled in the theme editor from these sections, with no code, and Theme Check passes.

### Stage 6: Bundle pricing
Two ways to give a setup its 5% saving.
- [ ] **A. No code:** Shopify's Bundles app. Note what it handles and what it can't.
- [ ] **B. Custom:** a small app with a Shopify Function: a discount Function, or a cart transform (price changes there are available on Plus and development stores).

**Done when:** a setup added from the builder shows the saving in the cart and at checkout, in test mode.

### Stage 7: Analytics
- [ ] The theme publishes its own events (`builder_add_to_cart`, `fit_check_completed`, `collection_filter`…).
- [ ] A **custom pixel** under Customer Events receives them along with Shopify's standard events. A real build would forward them to an analytics tool.

**Done when:** a click through the builder shows every event arriving in the pixel, checkout steps included.

### Stage 8: Speed and SEO
- [ ] Mobile Lighthouse on the landing page, a collection and a product page; fix what belongs in the theme.
- [ ] Titles and meta descriptions per page, product structured data, image sizes and alt text.
- [ ] Benchmark against a large furniture retailer's product page, which loaded 178 scripts and painted its main image after about 4.4 s in one desktop measurement.

**Done when:** mobile Lighthouse performance is 90+ on all three pages, with before/after numbers written down.

### Stage 9: Case-study pages
- [ ] Assortment, growth plan and reasoning as Shopify pages, using a custom `page.case-study` template.
- [ ] A scoring table with working sliders (one small JavaScript section).

**Done when:** the whole story lives on the one password-protected store.

### Stage 10: Demo-ready
- [ ] Publish the Branch Play theme on the dev store, with the password page still on. Duplicate the previous live theme first, as the rollback.
- [ ] A 5-minute demo: the problem, the category bet, a walk through the store, the admin (metafields, editor, Function), then the numbers.

**Done when:** you can give the demo without notes, including the admin side.

## Done when
- Every stage above is ticked, with its check passing.
- Theme Check shows no new errors over the Horizon baseline.
- Mobile Lighthouse performance is 90+ on the landing, collection and product pages.
- You can give the 5-minute demo without notes.

## About the theme code
Horizon's licence allows building themes for Shopify stores but not publishing derived theme code elsewhere. So the capstone theme lives in a private repository and on the development store, and this course links to Shopify's public Horizon source, pinned to the version used.
