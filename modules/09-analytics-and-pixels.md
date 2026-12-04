# Module 9: Analytics, Customer Events and Web Pixels

> **Time:** about 4 hours · **You'll build:** a custom pixel that logs every standard event and receives two custom events from the sandbox theme · **Prerequisites:** Module 7 (the setup builder); Module 8 helps for app pixels

## Why this matters
A brand decides what to build from funnel data: who viewed the gaming collection, who used the setup builder, who reached checkout and bought. On Shopify that data no longer comes from scripts pasted into the theme. It flows through **Customer Events**, a single event stream across storefront and checkout that sandboxed **pixels** subscribe to, gated by the visitor's consent. If you can wire a feature's events into that stream, marketing can measure it the day it ships.

## Learning goals
- You can explain why tracking moved out of theme code and checkout, and what replaced it.
- You can name the standard events and read an event's data in a pixel.
- You can write a custom pixel and say what its sandbox can and can't do.
- You can publish custom events from a theme with `Shopify.analytics.publish` and receive them in a pixel.
- You can explain how consent settings decide whether a pixel runs.
- You can choose between the Google & YouTube app and a custom pixel for GA4.

## Concepts

### Why tracking left theme code
Tracking used to mean `<script>` tags in `theme.liquid`, plus `checkout.liquid` or the "additional scripts" box on the Thank you page for conversions. Checkout extensibility removed both: `checkout.liquid` and additional scripts on the Thank you and Order status pages were sunset on August 28, 2025, and script tags there ended on August 28, 2025 for Plus and August 26, 2026 for other plans. Theme code never runs in checkout at all.

What replaced them:

```
storefront (theme)        checkout          Thank you page
   │ page_viewed            │ checkout_started   │ checkout_completed
   │ product_added_to_cart  │ payment_info_…     │
   │ + your custom events   │                    │
   └──────────────┬─────────┴────────────────────┘
                  ▼
        Shopify Customer Events (one stream, consent-aware)
                  │
      ┌───────────┴─────────────┐
      ▼                         ▼
 app pixels                custom pixels
 (strict sandbox:          (lax sandbox:
  web worker)               iframe)
      │                         │
      └──► GA4, Meta, your endpoint …
```

Because pixels run sandboxed, they can't break the page or read checkout form fields, and Shopify withholds them until the visitor's consent allows it.

### Customer Events in the admin
**Settings → Customer events** lists two kinds of pixel:
- **App pixels**, installed by apps (Google & YouTube, Meta, Klaviyo…). Built as a web pixel app extension, they run in a **strict sandbox** (a web worker) with only `self`, `console`, timers and `fetch` guaranteed; no DOM.
- **Custom pixels**, JavaScript pasted in by the merchant, running in a **lax sandbox**: an `<iframe sandbox="allow-scripts allow-forms">`. They can load a vendor SDK, but can't reach the top page. `window.location` is the iframe's, not the shopper's page.

Each custom pixel has **Customer privacy** settings: **Permission** (by default it requires Marketing and Analytics consent) and **Data sale** (by default it counts as data sale, so it doesn't run for visitors who opted out). Then it's **Connect**ed (running) or disconnected, and **Test** opens your store with the **Shopify Pixel Helper**, which lists each event the pixel received, green for success and red for a failing callback.

### Standard events
Shopify emits these itself; you can't publish them, only subscribe:

| Storefront | Checkout |
|---|---|
| `page_viewed` | `checkout_started` |
| `product_viewed` | `checkout_contact_info_submitted` |
| `collection_viewed` | `checkout_address_info_submitted` |
| `search_submitted` | `checkout_shipping_info_submitted` |
| `product_added_to_cart` | `payment_info_submitted` |
| `product_removed_from_cart` | `checkout_completed` |
| `cart_viewed` | `alert_displayed`, `ui_extension_errored` |

**DOM events** (`clicked`, `form_submitted`, `input_changed`, `input_focused`, `input_blurred`) report interactions, and **custom events** are whatever you publish. Group subscriptions save typing: `all_events`, `all_standard_events`, `all_custom_events`, `all_dom_events`.

Every event has `id`, `clientId`, `name`, `seq`, `timestamp`, `type`, `context` (a snapshot of the top page's `document`, `navigator` and `window`) and `data`. For `product_added_to_cart`, `data.cartLine` holds the merchandise, quantity and cost. Read the shopper's real URL from `event.context.document.location.href`, not `window.location`.

**Don't confuse these with Module 7's storefront events.** `shopify:cart:lines-update` is a DOM event between a theme and apps on the page, for UI. Web pixel events are an analytics stream, sandboxed and consent-gated.

### Custom pixels
A custom pixel is plain JavaScript. Shopify has already destructured `analytics`, `browser` and `init` for you, and the full `api` object is there too:

```js
analytics.subscribe('all_standard_events', (event) => {
  console.log('[branch-play pixel]', event.name, event.data);
});

analytics.subscribe('product_added_to_cart', (event) => {
  const line = event.data?.cartLine;
  console.log(line?.merchandise?.product?.title, line?.quantity);
});
```

- **`init`** is a snapshot taken when the page rendered: `init.data.cart`, `init.data.customer` (null when logged out), `init.data.shop`, and `init.customerPrivacy`.
- **`browser`** offers `browser.cookie`, `browser.localStorage` and `browser.sessionStorage`, all async (they run in the top frame), so `await` them. `browser.sendBeacon` is deprecated; use `fetch` with `keepalive: true`.
- **`api.customerPrivacy.subscribe('visitorConsentCollected', …)`** tells you when consent changes, with `analyticsProcessingAllowed`, `marketingAllowed`, `preferencesProcessingAllowed` and `saleOfDataAllowed`.

No HTML: vendor snippets must be converted to JavaScript that creates its own script elements. And no DOM scraping. If you need data from the page, publish it as a custom event.

### App pixels
For anything that ships to several stores, or that a merchant shouldn't edit, build a **web pixel app extension** instead: `shopify app generate extension --template web_pixel`. The code wraps the same API in `register(({ analytics, browser, init, settings }) => { … })`, declares its consent needs in `shopify.extension.toml`, and is activated per store with the `webPixelCreate` mutation, which also sets its settings (an account ID, say):

```toml
[customer_privacy]
analytics = true
marketing = false
preferences = false
sale_of_data = "disabled"
```

If you declare `[customer_privacy]`, declare all four purposes. Shopify's guidance is clear that developers should prefer app pixels over asking merchants to paste custom ones.

### Publishing custom events from the theme
Anything only the theme knows (a setup was built, a fit check passed) becomes a custom event:

```js
window.Shopify?.analytics?.publish('branch_play:setup_builder_add_to_cart', {
  setupId,
  itemCount: items.length,
  variantIds: items.map((item) => item.id),
});
```

Subscribers receive your object as `event.customData`. Prefix names with something unique (`branch_play:`) so you never collide with an app's events. Two cautions: anyone can call `Shopify.analytics.publish` from the browser console, so treat custom events as untrusted input downstream; and publish only what analysis needs. A fit check should send "fits" or "too tall", not the visitor's height.

### Consent and the Customer Privacy API
Pixels never decide consent; Shopify does. In regions that require opt-in, a pixel's callbacks run only once the visitor allows the purposes the pixel requires, and earlier events are then replayed. In opt-out regions they run until the visitor opts out. Shopify's own cookie banner feeds this automatically.

A theme or third-party banner talks to the **Customer Privacy API**: load it with `window.Shopify.loadFeatures([{ name: 'consent-tracking-api', version: '1.0' }], callback)`, then use `window.Shopify.customerPrivacy` (`setTrackingConsent`, `currentVisitorConsent()`, `analyticsProcessingAllowed()`…). Record consent only in response to the visitor's action, and never write Shopify's cookies yourself. A banner app that doesn't sync to this API leaves pixels waiting for consent that never arrives.

### GA4: the Google & YouTube app or a custom pixel
The **Google & YouTube app** installs an app pixel that sends GA4 ecommerce events (views, add to cart, checkout, purchase) and handles consent mode for you. Google states that running Google tags inside a Shopify custom pixel isn't a supported setup: signals outside the sandbox are lost and features such as enhanced conversions or cross-domain measurement may not work. Use the app for GA4. Use a custom pixel (or your own app pixel) for events GA4 doesn't model, such as setup builds, and for warehouses or CDPs. Never run both for the same GA4 property: every purchase would count twice.

### Testing and debugging
- **Pixel Helper** (custom pixel → **Test**): one pixel at a time, logs clear on navigation, shows "awaiting consent" when your consent settings hold it back.
- **Console:** pixel `console.log` output appears in DevTools; to inspect errors, pick the pixel's iframe in the console's context menu.
- **Custom events by hand:** call `Shopify.analytics.publish('branch_play:test', { ok: true })` in the console and watch it arrive.
- **Your development theme:** Test opens the live storefront. To see events from the sandbox theme, use the preview link that `shopify theme dev` prints (`?preview_theme_id=…`) in the Pixel Helper tab. If events don't arrive through the local `127.0.0.1` address, the preview link is the one to trust.

## Read
- [Web Pixels API](https://shopify.dev/docs/api/web-pixels-api): app vs custom pixels, event types and group subscriptions.
- [Standard events](https://shopify.dev/docs/api/web-pixels-api/standard-events): every event name and its `data`.
- [Publishing custom events](https://shopify.dev/docs/api/web-pixels-api/emitting-data): `Shopify.analytics.publish`, `customData` and naming.
- [About web pixels](https://shopify.dev/docs/apps/build/marketing-analytics/pixels): the strict and lax sandboxes and their limits, and how consent replays events.
- [Build a web pixel app extension](https://shopify.dev/docs/apps/build/marketing-analytics/build-web-pixels): `register`, `[customer_privacy]` and `webPixelCreate`.
- [Customer privacy in pixels](https://shopify.dev/docs/api/web-pixels-api/standard-api/customerprivacy): `visitorConsentCollected` and its flags.
- [Customer Privacy API](https://shopify.dev/docs/api/customer-privacy): how a theme or banner records and reads consent.
- [Limitations of using a custom pixel for conversion measurement on Shopify](https://support.google.com/analytics/answer/16000892): Google's own position on GA4 in custom pixels.

## Watch
- [Shopify Tutorial - Web Pixels](https://www.youtube.com/watch?v=bP5V0qCdtUM) — Stacking Context - Shopify Development Tutorials, Mar 2024, ~26 min. Sandboxing, the event payloads, custom events and the Customer Privacy API in one sitting. The admin screens have moved slightly since; the API hasn't.
- [Google Analytics Ecommerce Tracking for Shopify – Google App vs. Custom Pixel](https://www.youtube.com/watch?v=5GVIrxZdlPY) — Loves Data, Jun 2025, ~8 min. The trade-offs, consent mode and how to spot duplicate purchase events in GA4 DebugView.

## Exercises

### Warm-up (20 min): a pixel that logs everything
1. In the admin, go to **Settings → Customer events → Add custom pixel** and name it `branch-play-debug`.
2. Under **Customer privacy**, set **Permission** so no consent is required and **Data sale** so it doesn't count as a data sale (it's a debug pixel that sends nothing anywhere).
3. Paste a pixel that subscribes to `all_standard_events` and logs `event.name`, `event.context.document.location.href` and `event.data`. Save and **Connect**.
4. Click **Test**, then browse: home, a collection, a product, add to cart, the cart, and checkout as far as the payment step.

**Done when:** the Pixel Helper shows green dots for `page_viewed`, `collection_viewed`, `product_viewed`, `product_added_to_cart`, `cart_viewed` and `checkout_started`.

### Build (1–2 h): custom events from the sandbox theme
1. In `assets/setup-builder.js` (Module 7), after a successful add, publish `branch_play:setup_builder_add_to_cart` with the setup ID, item count and variant IDs.
2. Add a small fit check to the sandbox: `sections/fit-check.liquid` with a height input (cm) and a chair select, plus a custom element that compares the height against a range in a `data-` attribute and shows "fits" or "try the Ergonomic Chair Pro". On submit, publish `branch_play:fit_check_completed` with the chair handle and the **result only**.
3. Extend the pixel to subscribe to `all_custom_events` and log `event.name` and `event.customData`.
4. Run `shopify theme dev` on the sandbox, open its preview link in the Pixel Helper tab, build a setup and run the fit check.
5. Note in PROGRESS.md how many `product_added_to_cart` events one setup add produced, and why that matters for analysis.

**Done when:** the Pixel Helper (or the console) shows both custom events with your payloads, and no event contains the visitor's height.

<details><summary>Hint: guarding publish</summary>
`window.Shopify.analytics` exists on the online store, but not in every context (a local HTML file, a broken load). Use optional chaining so analytics can never break the add to cart.
</details>

<details><summary>Hint: nothing arrives</summary>
Check the pixel is Connected and not "awaiting consent", that you're on the development theme's preview, and that the event name in `publish` matches what you expect. Then publish one by hand from the console.
</details>

### Stretch (optional): forward to a test endpoint
1. In the Branch Play Next.js app, add a route handler (for example `src/app/api/pixel/route.ts`) that logs the request body and returns 204, and deploy it to a preview.
2. In the pixel, `fetch` that URL for the two custom events and `checkout_completed`, with `method: 'POST'`, `keepalive: true` and a JSON string body. Only send when `init.customerPrivacy` (updated by `visitorConsentCollected`) allows analytics.
3. Handle CORS: a pixel's request comes from a sandboxed origin, so the route must answer cross-origin requests (or you send a body that avoids a preflight).

**Done when:** the preview's function logs show one entry per custom event, and none arrive after you decline analytics on the cookie banner.

## Check yourself

1. Why can't tracking live in `theme.liquid` any more?
<details><summary>Answer</summary>
Theme code never ran in checkout, and the checkout-side options (`checkout.liquid`, additional scripts, script tags on Thank you and Order status) are gone. Customer Events is the only stream covering storefront and checkout, and it applies consent for you.
</details>

2. Strict vs lax sandbox?
<details><summary>Answer</summary>
App pixels run in a web worker with a few guaranteed globals and no DOM. Custom pixels run in a sandboxed iframe: they can load vendor SDKs but can't reach the top page, so `window.location` is the iframe's. Both get page data through events and `init`.
</details>

3. How does the theme tell a pixel that a setup was built, and what's the risk?
<details><summary>Answer</summary>
`Shopify.analytics.publish('branch_play:setup_builder_add_to_cart', data)`; subscribers read `event.customData`. Anyone can publish the same event from the console, so downstream systems must treat it as untrusted.
</details>

4. A visitor in the EU hasn't answered the cookie banner. What does your pixel see?
<details><summary>Answer</summary>
Nothing yet, if it requires analytics or marketing permission. Once the visitor consents, Shopify replays the events registered earlier. If the store uses a third-party banner that doesn't sync to the Customer Privacy API, the pixel waits indefinitely.
</details>

5. GA4: Google & YouTube app or custom pixel?
<details><summary>Answer</summary>
The app for standard GA4 ecommerce; Google doesn't support Google tags in custom pixels. Custom or app pixels for extra events and other destinations. Never both for one property, or purchases double count.
</details>

6. Marketing wants the fit check's height and weight in GA4. What do you say?
<details><summary>Answer</summary>
Send the outcome (fits, too tall, recommended chair), not body measurements. It's enough to analyse conversion, avoids collecting personal data the privacy policy may not cover, and nothing sensitive leaks to vendors.
</details>

## In the capstone
- **Analytics stage.** A `branch-play-analytics` custom pixel on the dev store logs the Branch Play funnel: gaming collection views, setup builder adds, fit checks, checkout started and completed.
- **Setup builder and fit check** (Horizon versions) publish `branch_play:setup_builder_add_to_cart` and `branch_play:fit_check_completed`.
- **Measurement plan** in the capstone README names each event, its payload, and which question it answers ("do builder users convert better than single-item shoppers?").

## Proof for your portfolio
- [ ] Commit the pixel code (as `analytics/custom-pixel.js` in the course repo) and the theme changes that publish events.
- [ ] Screenshots: the Pixel Helper with standard events, and both custom events with their payloads.
- [ ] In PROGRESS.md: your event naming scheme, what one setup add produced, and the GA4 decision in two sentences.
