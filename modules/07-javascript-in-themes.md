# Module 7: JavaScript in themes

> **Time:** about 6 hours · **You'll build:** a "setup builder lite" section that adds a chair, a desk and add-ons in one cart request, then refreshes the cart count and a drawer without a page reload · **Prerequisites:** Modules 2–4 (Liquid, theme architecture, core pages)

## Why this matters
Liquid renders the page once, on the server. Everything after that (adding a setup to the cart, opening a drawer) is JavaScript talking to a few storefront endpoints. On a Plus brand team that's where most conversion work lives, and where themes get slow and inaccessible. The platform's own patterns let you ship interactive features without a framework and without fighting the theme.

## Learning goals
- You can build a feature that works as plain HTML, then enhance it with a custom element.
- You can explain how Horizon's `Component` base class wires refs and declarative event handlers, and cite the file.
- You can add several variants in one `/cart/add.js` call with line item properties, and handle its errors.
- You can re-render sections with the Section Rendering API, both on its own and bundled into a cart request.
- You can open a drawer with correct focus handling and announce cart changes to screen readers.
- You can choose between `{% javascript %}`, an asset file, `defer` and `type="module"`.

## Concepts

### Start with HTML that works
Progressive enhancement means the feature works with JavaScript off, and JavaScript makes it better. In a theme this is cheap: a `<form action="{{ routes.cart_add_url }}" method="post">` already adds to cart. Your script intercepts `submit`, does the same with `fetch`, and updates the page in place. If the script fails (slow network, an app's syntax error), the shopper can still buy. The HTML version also forces you to model the feature as data the server understands, which is exactly what the Ajax version sends.

### Custom elements: the standard pattern
Shopify's themes use the browser's custom elements instead of a framework. You register a tag name, and the browser runs your class whenever that tag appears, including in HTML you swap in from the server.

```js
class SetupBuilder extends HTMLElement {
  connectedCallback() {
    this.form = this.querySelector('form');
    this.form.addEventListener('submit', this.onSubmit);
  }

  disconnectedCallback() {
    this.form.removeEventListener('submit', this.onSubmit);
  }

  onSubmit = async (event) => {
    event.preventDefault();
    // collect the selection, POST it, update the page
  };
}

if (!customElements.get('setup-builder')) {
  customElements.define('setup-builder', SetupBuilder);
}
```

The markup stays in Liquid; the element only adds behaviour. The `customElements.get` guard avoids a "name already defined" error if the script is included twice.

**Horizon's base class** is `Component` in [assets/component.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/component.js) (line 39). It extends `DeclarativeShadowElement` (line 8) and adds:

1. **Refs.** Any descendant with `ref="name"` appears as `this.refs.name` (`ref="name[]"` makes an array), kept current by a `MutationObserver`; `requiredRefs` throws if markup is missing a piece. Compare [assets/cart-icon.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/cart-icon.js) with the `ref` attributes in [snippets/cart-bubble.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/cart-bubble.liquid).
2. **Declarative events.** One listener per event type on `document` (`registerEventListeners`, line 214). `on:click="/close"` calls `close` on the closest component; `on:click="#cart-drawer/close"` targets one by ID ([snippets/cart-drawer.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/cart-drawer.liquid), line 69).
3. **`updatedCallback`.** Runs when a Section Rendering response is morphed into the component, so refs refresh.

Horizon maps these modules in an import map in [snippets/scripts.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/scripts.liquid), so files can `import { Component } from '@theme/component'`. The Skeleton sandbox has none of this; you'll extend `HTMLElement` directly.

### Talking between components: events
Components shouldn't call each other's methods. The builder announces what happened; anyone interested listens.

```js
this.dispatchEvent(new CustomEvent('setup:added', {
  bubbles: true,
  detail: { itemCount, sections: data.sections },
}));

// elsewhere
document.addEventListener('setup:added', (event) => render(event.detail));
```

Horizon keeps theme-specific event names in [assets/events.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/events.js). For cart changes it uses something newer: **standard storefront events and actions** (June 2026). Themes dispatch events such as `shopify:cart:lines-update` and `shopify:product:view`, which apps listen to instead of scraping the DOM. Apps call actions such as `Shopify.actions.openCart`, which a theme can configure. In Horizon, the import map points `@shopify/events` at `https://cdn.shopify.com/storefront/standard-events.js`; [assets/product-form.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/product-form.js) dispatches a `CartLinesUpdateEvent` with a promise before its fetch (line 439) and resolves it with the cart; [assets/cart-icon.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/cart-icon.js) listens and waits for that promise; [assets/standard-actions-override.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/standard-actions-override.js) makes `openCart` open Horizon's drawer.

Plain `CustomEvent`s are fine for your own wiring. For cart changes, also dispatching the standard event means upsell apps and agents see your builder's adds like any other add.

### The Cart Ajax API
All cart endpoints live under the storefront's locale root. Build URLs from `window.Shopify.routes.root` (it is `/` on the default locale and `/fr/` on a French one), never a hard-coded `/cart/add.js`, or a translated storefront silently switches the shopper's language.

| Endpoint | What it does |
|---|---|
| `POST {root}cart/add.js` | Adds one or more variants: `{ items: [{ id, quantity, properties, selling_plan }] }` |
| `GET {root}cart.js` | The whole cart as JSON (`items`, `item_count`, `total_price` in cents…) |
| `POST {root}cart/change.js` | Changes **one** line: by `id` (variant ID or line `key`) or `line` (1-based), with `quantity` (0 removes) |
| `POST {root}cart/update.js` | Changes many lines at once with `updates`, plus `note`, `attributes` and `discount` |

```js
const response = await fetch(`${window.Shopify.routes.root}cart/add.js`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
  body: JSON.stringify({
    items: [
      { id: chairVariantId, quantity: 1, properties: { _setup: setupId } },
      { id: deskVariantId, quantity: 1, properties: { _setup: setupId } },
    ],
    sections: 'cart-count,cart-drawer',
  }),
});
const data = await response.json();
if (!response.ok) throw new Error(data.description || data.message);
```

Things to know:
- **Properties split lines.** The same variant with different `properties` becomes a separate line, which keeps two setups distinguishable. Keys starting with `_` are, by convention, hidden from the shopper by the theme.
- **Errors** come back as `{ status, message, description }`. A stock overflow adds what's available *and* returns 422, so one `items` call is not all-or-nothing. Re-read the cart after an error.
- **Use `update.js` with line keys, not variant IDs**, when a variant can appear on several lines; the variant ID updates the first match only.
- **Send cart writes one at a time.** Overlapping requests can resolve in either order and paint a stale cart. Horizon's product form queues add-to-cart clicks while a variant change is loading.

### The Section Rendering API
The Section Rendering API renders a section's Liquid against the current cart and page and returns only that HTML, so you refresh the drawer without a second renderer in JavaScript.

- `?section_id=cart-drawer` on any page URL returns that section as raw HTML.
- `?sections=cart-count,cart-drawer` returns JSON, `{ "cart-count": "<div id=\"shopify-section-cart-count\"…", … }`, up to five sections.
- Cart endpoints accept the same `sections` parameter (**bundled section rendering**), so one request both changes the cart and returns the fresh HTML. `sections_url` sets which page they render against.

Section IDs trip people up. A section included with `{% section 'cart-drawer' %}` uses its file name. Sections in JSON templates and section groups get generated IDs like `sections--1234__header`; read them from `section.id`, never hard-code them. A section file that isn't on the page still renders, with default settings, so small "API-only" sections (Dawn's `cart-icon-bubble`) exist just to be fetched.

```
click "Add setup"
  │
  ├─ setup-builder: preventDefault, read the checked variant IDs
  ├─ POST {root}cart/add.js { items:[chair, desk, add-ons], sections:"cart-count,cart-drawer" }
  │      Shopify adds the lines, then renders both sections against the new cart
  ├─ response { items:[…], sections:{ "cart-count":"<div…>", "cart-drawer":"<div…>" } }
  ├─ swap #cart-count and the drawer body with the fresh HTML (skip any null)
  ├─ dispatch "setup:added" (bubbles) → other components update themselves
  └─ open the drawer, move focus into it, announce "3 items added"
```

Replace the smallest element you can: swapping a big `innerHTML` loses focus, scroll position and typed text. Horizon *morphs* new HTML into the old DOM ([assets/morph.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/morph.js), used by [assets/section-renderer.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/section-renderer.js)), changing only nodes that differ.

**Gotcha:** a `sections` value that fails to render comes back as `null` with an HTTP 200. Always check before parsing.

### Product recommendations
`{{ routes.product_recommendations_url }}` takes `product_id`, `limit` (1–10) and `intent` (`related` or `complementary`; complementary products are set in the Search & Discovery app). Add `section_id` to get a rendered section, where `recommendations.performed?` and `recommendations.products` are filled in; the `.json` variant returns data. The `recommendations` object is only populated through this endpoint, so themes fetch it after load. See [blocks/product-recommendations.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/product-recommendations.liquid) (line 42) and [assets/product-recommendations.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/product-recommendations.js) (line 118).

### Accessibility: live regions and focus
Screen reader users don't see a badge change. Announce it with a live region that is in the page *before* you write to it:

```html
<div class="visually-hidden" role="status" aria-live="polite" aria-atomic="true"></div>
```

Horizon's buy buttons use the same shape ([blocks/buy-buttons.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/buy-buttons.liquid), line 55). Write a sentence ("3 items added to cart"), not a number.

Drawers follow the modal rules: focus moves in on open, Tab stays inside, Esc closes, focus returns to the opener. A `<dialog>` opened with `showModal()` gives you the trap, Esc and an inert background; you still choose where focus lands and restore it. The comment atop [assets/theme-drawer.js](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/assets/theme-drawer.js) explains Horizon's version (`showModal()` on narrow screens, `show()` plus `trapFocus` on wide ones).

### Loading JavaScript
- **`defer`**: download in parallel, run after the HTML is parsed, in document order. The default for theme scripts.
- **`type="module"`**: deferred automatically, can `import`, runs once per URL however many times it's included. Horizon loads every component this way, for example `<script type="module" src="{{ 'cart-icon.js' | asset_url }}" fetchpriority="low"></script>` in [snippets/header-actions.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/header-actions.liquid).
- **`async`**: runs whenever it arrives. Only for independent third-party scripts.
- **`{% javascript %}`**: code inside a section, block or snippet. Shopify bundles these per file type, loads the bundle with `defer` through `content_for_header`, and scopes each in its own function. Liquid isn't rendered inside, it's included once per file (not per instance), and it isn't a module. Good for small behaviour that travels with its section; use an asset file for anything you import or share.

Pass per-instance data through `data-` attributes, not by printing Liquid into JavaScript. Keep the first render server-side and load extra code on interaction (`import()` in an event handler).

**Gotcha:** `{{ 'file.js' | asset_url | script_tag }}` on its own gives you a plain blocking `<script>`. Pass the attributes (`script_tag: type: 'module'` or `script_tag: defer: true`) or write the tag yourself.

## Read
- [Cart API reference](https://shopify.dev/docs/api/ajax/reference/cart): every endpoint, error shapes and bundled section rendering.
- [Section Rendering API](https://shopify.dev/docs/api/section-rendering): `section_id` vs `sections`, how section IDs are formed, and locale-aware URLs.
- [Product Recommendations API](https://shopify.dev/docs/api/ajax/reference/product-recommendations): parameters, `intent`, and the HTML vs JSON endpoints.
- [Section and block assets](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-assets): how `{% javascript %}` is bundled and served.
- [Performance best practices](https://shopify.dev/docs/storefronts/themes/best-practices/performance): `defer` vs `async`, and importing on interaction.
- [Accessibility best practices](https://shopify.dev/docs/storefronts/themes/best-practices/accessibility): focus and live-region rules for drawers.
- [Standard events and actions](https://shopify.dev/docs/storefronts/themes/best-practices/standard-events-and-actions): why themes emit `shopify:` events and how actions fall back.

## Watch
- [Shopify Section Rendering API – Update Sections Without Page Reload](https://www.youtube.com/watch?v=s1khSuOyAUA) — Coding with Jan - Shopify Developer, Mar 2025, ~14 min. Watch him inspect a real cart request in the Network tab, then call the API from the console.
- [Shopify Horizon Theme - ES Modules, View Transitions, Nested CSS, Container Queries & more](https://www.youtube.com/watch?v=Rxlj4ONnYLg) — Code with Chris the Freelancer, Jun 2025, ~35 min. Watch how the import map and module components fit together; Horizon has changed since, so trust the files on disk where they differ.

## Exercises

### Warm-up (20 min)
1. Start the sandbox preview: `shopify theme dev --store branch-play-demo.myshopify.com --path course-theme --port 9293`.
2. Create `snippets/cart-count.liquid` that prints `<span id="cart-count">` with the item count inside. Render it from `sections/header.liquid` in place of the existing `<sup>` markup.
3. Create an API-only section, `sections/cart-count.liquid`, that only renders that snippet and has a minimal `{% schema %}`.
4. In the preview's console, add any variant with `fetch(window.Shopify.routes.root + 'cart/add.js', …)` and an `items` array, then fetch `window.Shopify.routes.root + '?sections=cart-count'` and log the JSON.

**Done when:** the console shows JSON with a `cart-count` key containing the new count, and the header still shows the count on a normal load.

<details><summary>Hint</summary>
Find a variant ID by fetching `/products/<handle>.js` in the console. The section HTML arrives wrapped in `<div id="shopify-section-cart-count" …>`.
</details>

### Build (2–3 h): setup builder lite
1. **HTML first.** Create `sections/setup-builder.liquid` with three `product_list` settings (`chairs`, `desks`, `add_ons`) and a `presets` entry, and add it to the home page in the editor. Inside a `<setup-builder>` tag, render a real `<form action="{{ routes.cart_add_url }}" method="post">`: radios for one chair and one desk (value = `selected_or_first_available_variant.id`), checkboxes for add-ons, prices with `money`, a submit button.
2. **Check the no-JS path.** Name the inputs so a plain post carries several items (`items[0][id]`, `items[0][quantity]`, `items[1][id]`…). Turn JavaScript off in DevTools, submit, and record in PROGRESS.md exactly what reached `/cart`.
3. **Enhance.** Create `assets/setup-builder.js` with the custom element, loaded with `<script type="module" src="{{ 'setup-builder.js' | asset_url }}"></script>`. On submit, build an `items` array, give every line the same `properties._setup` value (a short random ID), and send **one** `POST` to `cart/add.js` with `sections: 'cart-count,cart-drawer'`.
4. **Drawer.** Create `sections/cart-drawer.liquid` (a `<dialog>` listing `cart.items` with `item.final_line_price | money`) and include it in `layout/theme.liquid` with `{% section 'cart-drawer' %}`. After an add, swap `#cart-count` and the drawer content from `data.sections`, then `showModal()`.
5. **Events and accessibility.** Dispatch a bubbling `setup:added` event and make the cart count listen for it. Announce the add in a `role="status"` region. Focus moves into the drawer, Esc closes it, focus returns to the button.
6. **Errors.** On a failed response (try a quantity above stock), show and announce the API's `description`, then re-read `cart.js` so the count is honest.
7. **Shareable state.** On change, write the selection to `?setup=` with `history.replaceState` (say, comma-separated variant IDs). On `connectedCallback`, read it and check the matching inputs. Add a "Copy link" button.
8. Run `shopify theme check --path course-theme`.

**Done when:**
- The Network tab shows one `cart/add.js` request per click carrying every item, and no page load.
- Count and drawer update from that response; `cart.js` shows the same `_setup` on each line.
- Keyboard only: pick, add, land in the drawer, Esc, back on the button.
- The copied link preselects the same setup in a new tab.
- Theme Check reports no errors in your new files.

<details><summary>Hint: reading the selection</summary>
`new FormData(form)` gives you every checked input. Turn each `items[N][id]` into `{ id: Number(value), quantity: 1, properties: { _setup } }`. The Ajax API wants numeric variant IDs, not GIDs.
</details>

<details><summary>Hint: swapping section HTML</summary>
Parse each string with `new DOMParser().parseFromString(html, 'text/html')`, find `#cart-count` (or the drawer's inner element), and `replaceWith` the live one. Skip `null` values.
</details>

<details><summary>Hint: Liquid and the query string</summary>
Liquid has no supported way to read `?setup=`, so the server renders the default selection and the element applies the URL state when it connects.
</details>

### Stretch (optional)
- **Optimistic UI with rollback.** Bump the count and show an "adding…" state *before* the response. On error, restore the previous count and HTML and say why in the live region. Throttle to "Slow 3G" to watch both paths.
- **Speak the standard.** Import `CartLinesUpdateEvent` from `https://cdn.shopify.com/storefront/standard-events.js`, dispatch it around your add, and resolve its promise with `CartLinesUpdateEvent.createCartFromAjaxResponse()` on a fresh `cart.js`. Log it from a `document` listener.

## Check yourself

1. Why do Shopify themes use custom elements rather than React or jQuery?
<details><summary>Answer</summary>
They're built into the browser, so there's no runtime to ship, and they upgrade themselves whenever matching HTML appears, which suits a server-rendered theme that swaps in section HTML. A framework would mean rendering in JavaScript (slower first paint, duplicated templates) or hydrating Liquid output.
</details>

2. You need to add three variants. Why one `/cart/add.js` call instead of three?
<details><summary>Answer</summary>
One round trip, one re-render, no race between writes, and bundled sections return fresh HTML in the same response. It isn't atomic: if one item is short on stock, Shopify adds what it can and returns 422, so re-read the cart.
</details>

3. How do you get the ID of the header section to re-render it, and what happens if you request a section that isn't on the page?
<details><summary>Answer</summary>
Section-group IDs are generated (`sections--…__header`), so print `section.id` into a `data-section-id` attribute or read the wrapper's `id`. A section file not on the page renders with default settings; a missing one returns `null`.
</details>

4. Why `window.Shopify.routes.root + 'cart/add.js'` instead of `'/cart/add.js'`?
<details><summary>Answer</summary>
Multi-language stores serve locales under prefixes such as `/fr/`. The root keeps requests, and the section HTML they return, in the shopper's locale.
</details>

5. When would you use `{% javascript %}` and when an asset file?
<details><summary>Answer</summary>
`{% javascript %}` keeps a small script with its section: deferred, scoped, once per file, no Liquid, not a module. Shared code and anything with imports belongs in an asset file, which can be a module, preloaded and cached on its own.
</details>

6. A shopper using a screen reader adds a setup. What do they hear, and where is their focus?
<details><summary>Answer</summary>
A live region announces "3 items added to cart". Focus moves into the drawer, stays there, and returns to the add button when it closes.
</details>

7. What are standard storefront events, and why would a theme team care?
<details><summary>Answer</summary>
A 2026 contract between themes and the apps and agents on them. Themes dispatch events such as `shopify:cart:lines-update`; apps listen instead of scraping the DOM. Apps call actions such as `Shopify.actions.openCart`, which the theme configures. A cart feature that skips the event is invisible to apps relying on it.
</details>

## In the capstone
- **Setup builder stage.** The Branch Play landing page gets a Horizon version of this builder: a `Component` subclass with `ref`s, loaded through the import map, posting one `items` array and dispatching `shopify:cart:lines-update` so Horizon's cart icon and drawer update.
- **The `_setup` property** written by the builder is what Module 8's discount Function reads to give complete setups 5% off.
- **Chair fit check.** A small custom element on chair pages; in Module 9 it publishes `fit_check_completed` to your pixel.

## Proof for your portfolio
- [ ] Commit `sections/setup-builder.liquid`, `sections/cart-drawer.liquid`, `sections/cart-count.liquid`, `snippets/cart-count.liquid` and `assets/setup-builder.js` with a clear message.
- [ ] Screenshot or short screen recording: the Network tab showing one `cart/add.js` request and its `sections` response, with the drawer open.
- [ ] In PROGRESS.md: what happened with JavaScript off, one bug you hit (section `null`, focus lost, wrong section ID…) and how you found it, and a link to a `?setup=` URL.
