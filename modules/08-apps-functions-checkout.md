# Module 8: Apps, Shopify Functions and checkout (Plus)

> **Time:** about 6 hours · **You'll build:** a custom app with a discount Function that takes 5% off every complete setup in the cart · **Prerequisites:** Module 7 (the setup builder writes the `_setup` line property this module reads)

## Why this matters
A theme can't change prices, shipping options or checkout rules. On Shopify Plus that work happens in apps: Shopify Functions for backend logic, checkout UI extensions for what the buyer sees. Scripts, the old Plus tool, stopped running on June 30, 2026, so every Plus promotion now runs on Functions. Knowing what each API can do, and what needs Plus, lets you scope a promotion in one conversation.

## Learning goals
- You can explain public vs custom distribution and scaffold an app with the Shopify CLI.
- You can name the current Function APIs, their targets, and which need Plus.
- You can write a discount Function and test it with `shopify app function run`.
- You can activate a Function on a store with the Admin GraphQL API.
- You can explain what replaced Scripts and `checkout.liquid`, and which checkout targets need Plus.
- You can choose between the Shopify Bundles app and a custom cart transform.

## Concepts

### Apps in one page
An app is a configuration (`shopify.app.toml`), optionally a web app, and **extensions**: code Shopify runs inside its own surfaces (a Function in checkout, a Thank you page block, a pixel, a theme app block).

**Distribution** decides who can install it, and you can't change it later:
- **Public**: many merchants, reviewed, listed (or unlisted) in the App Store, can bill through Shopify.
- **Custom**: one store, or several stores in the same Plus organization, plus development stores. No review, no Shopify billing. This is what an in-house brand team builds.
- Apps created directly in the Shopify admin are a legacy type; existing ones keep working but new ones can't be created.

Apps live in your organization on the **Dev Dashboard** (`dev.shopify.com`). You create and run them with the CLI:

1. In Terminal, go to the folder where you keep projects (an app is its own project, not part of a theme), then create an app with no web UI, only extensions:
   ```bash
   shopify app init --template none --name branch-play-functions
   ```
2. Move into the new app's folder. Every `shopify app` command below runs from here:
   ```bash
   cd branch-play-functions
   ```
3. Add a discount Function to the app:
   ```bash
   shopify app generate extension --template discount --flavor vanilla-js --name setup-discount
   ```
4. Build it, install it on the dev store, and rebuild on every save. This keeps running until Ctrl+C:
   ```bash
   shopify app dev --store branch-play-demo.myshopify.com
   ```
5. When it works, release it as a new app version (in a second Terminal window, from the same folder):
   ```bash
   shopify app deploy
   ```

`--template none` gives an app with no web UI, enough for Functions; `reactRouter` adds an embedded admin app. The result:

```
branch-play-functions/
├─ shopify.app.toml              # app name, client ID, access scopes
├─ package.json
└─ extensions/
   └─ setup-discount/
      ├─ shopify.extension.toml  # type = "function", targets, input query, export
      ├─ schema.graphql          # the Function API schema for this version
      ├─ src/
      │  ├─ cart_lines_discounts_generate_run.graphql   # input query
      │  ├─ cart_lines_discounts_generate_run.js        # your logic
      │  └─ index.js
      └─ tests/fixtures/*.json   # sample inputs and expected outputs
```

`shopify app dev` installs the app on the dev store, rebuilds on save, streams Function runs, and opens GraphiQL when you press `g`.

### Shopify Functions
A Function is your code compiled to **WebAssembly**, run by Shopify in its own infrastructure at a fixed point in cart and checkout. You never host it. Each run is a pure transformation:

```
cart changes / checkout step
   │
   ├─ Shopify runs YOUR input query (GraphQL) against the cart  ──► input JSON
   ├─ Shopify calls your Wasm export, e.g. cart-lines-discounts-generate-run
   ├─ your code returns operations JSON (no side effects, no network)
   └─ Shopify validates and applies the operations
```

No network calls (a `fetch` target exists only for custom apps on Enterprise stores), no state between runs, and hard limits for carts up to 200 lines: 11 million instructions, 128 kB input, 40 kB output, a 256 KiB compiled binary, and an input query of at most 3,000 bytes and cost 30. If a run fails, Shopify ignores its output; the checkout carries on without your logic.

Any language that compiles to Wasm works. The CLI scaffolds **Rust** (Shopify's recommendation: far fewer instructions) and **JavaScript/TypeScript** (compiled to Wasm for you, easier to start). JavaScript is fine for a setup discount; choose Rust for heavy logic.

**The current Function APIs** (API version 2026-10):

| API | Target(s) | Use it for |
|---|---|---|
| Discount | `cart.lines.discounts.generate.run`, `cart.delivery-options.discounts.generate.run` | One Function that can discount lines, the order subtotal and shipping |
| Cart Transform | `cart.transform.run` | `lineExpand` (bundle → components), `linesMerge` (components → bundle line), `lineUpdate` (price, title, image) |
| Delivery Customization | `cart.delivery-options.transform.run` | Hide, rename or reorder delivery options |
| Payment Customization | `cart.payment-methods.transform.run` | Hide, rename or reorder payment methods |
| Cart and Checkout Validation | `cart.validations.generate.run` | Block checkout with an error ("Desks ship to Canada only") |
| Fulfillment Constraints | `cart.fulfillment-constraints.generate.run` | Force items to ship together or from one location |
| Order Routing (location rules) | — | Rank which location fulfils an order |

The **Discount Function API** replaced the separate Product, Order and Shipping Discount APIs, which the docs now call legacy. One discount carries **discount classes** (`PRODUCT`, `ORDER`, `SHIPPING`), and your Function should only return operations for the classes it was created with: `productDiscountsAdd`, `orderDiscountsAdd`, `deliveryDiscountsAdd`.

**Plan rules:** public apps with Functions work on any plan. Custom apps with Functions need Shopify Plus (development stores count). `lineUpdate` in Cart Transform works only on Plus and development stores. Each app can have one cart transform per store, and Shopify rejects cart transform operations on lines with a selling plan.

### Anatomy of a discount Function
The extension config ties a target to an input query and an export (from the CLI template, trimmed):

```toml
api_version = "2026-07"

[[extensions]]
name = "t:name"
handle = "setup-discount"
type = "function"

  [[extensions.targeting]]
  target = "cart.lines.discounts.generate.run"
  input_query = "src/cart_lines_discounts_generate_run.graphql"
  export = "cart-lines-discounts-generate-run"
```

The input query asks for exactly what the logic needs. Line item properties written by the theme are readable as `attribute(key:)`:

```graphql
query CartInput {
  cart {
    lines {
      id
      quantity
      setup: attribute(key: "_setup") { value }
      merchandise {
        ... on ProductVariant { product { productType } }
      }
    }
  }
  discount { discountClasses }
}
```

The run function returns operations. The template's shape, with your logic in the middle:

```js
import { DiscountClass, ProductDiscountSelectionStrategy } from '../generated/api';

export function cartLinesDiscountsGenerateRun(input) {
  if (!input.discount.discountClasses.includes(DiscountClass.Product)) {
    return { operations: [] };
  }
  const candidates = []; // one candidate per complete setup
  // … group lines by setup?.value, check for a Chair and a Desk, push:
  // { message: 'Setup 5%', targets: lines.map((l) => ({ cartLine: { id: l.id } })),
  //   value: { percentage: { value: 5 } } }
  return candidates.length
    ? { operations: [{ productDiscountsAdd: { candidates, selectionStrategy: ProductDiscountSelectionStrategy.All } }] }
    : { operations: [] };
}
```

After editing the input query, run `shopify app function typegen` so `generated/api` matches.

**Activation.** Deploying a Function does nothing on its own; a merchant-facing object must point at it. For discounts, run `discountAutomaticAppCreate` (or `discountCodeAppCreate`) with the Function's `functionHandle` and its `discountClasses`; since API 2025-10 the handle replaces looking up a function ID. For a cart transform, run `cartTransformCreate(functionHandle: …)`. The other APIs have their own create mutations.

### Testing Functions
- **`shopify app function run`** runs the built Wasm locally on an input JSON file: `--input` for the file, `--export` for the target's export name, `--json` for machine-readable output including the instruction count. Build first with `shopify app function build`.
- **`npm test`.** The template's Vitest tests run every `tests/fixtures/` file (input plus expected output) through the real Wasm.
- **`shopify app function replay`** replays a real run captured by `shopify app dev` against your current code; `--watch` re-runs on save. Use it when a fixture passes but the store doesn't.
- Dev Dashboard **Logs** (type: Function) show each run's input, output and errors.

**Gotcha:** a discount whose Function runs perfectly but whose discount is inactive, scheduled in the future, or blocked by `combinesWith` settings applies nothing, silently. Check the discount in the admin before you debug code.

### Scripts are gone
Shopify Scripts (Ruby that ran in checkout on Plus) could no longer be edited or published from April 15, 2026, and stopped executing on June 30, 2026. The mapping you'll be asked about:

| Script type | Now |
|---|---|
| Line item scripts (tiered pricing, BOGO, bundles) | Discount Function, Cart Transform |
| Shipping scripts (rename, hide, discount rates) | Delivery Customization, Discount Function (`SHIPPING` class) |
| Payment scripts (hide or reorder gateways) | Payment Customization |

Where a public app already does the job, Shopify points merchants there instead of custom code.

### Checkout extensibility
`checkout.liquid` let Plus stores rewrite checkout HTML. It's unsupported for the Information, Shipping and Payment steps; on the Thank you and Order status pages it was sunset, with additional scripts, on August 28, 2025. Script tags on those pages ended the same day for Plus and on August 26, 2026 for other plans. Custom checkout HTML broke whenever Shopify changed checkout; extensions run sandboxed at targets Shopify keeps stable.

What replaced it:
- **Checkout UI extensions** render at **targets**, static (fixed position) or block (placed by the merchant in the checkout and accounts editor). They use Preact and Polaris web components (`<s-banner>`, `<s-stack>`), read checkout state, can't touch the DOM, and come from `--template checkout_ui`. Extensions on the **Information, Shipping and Payment steps are Plus only**; the **Thank you and Order status pages** accept them on all paid plans. `purchase.thank-you.block.render` is read-only: the order already exists.
- **Branding.** The editor sets logo, colours and fonts on every plan. The **Checkout Branding API** (`checkoutBrandingUpsert`) gives Plus stores detailed control in code.
- **Functions** handle the logic: discounts, delivery and payment options, validation.
- **Web pixels** replace tracking scripts (Module 9).

```jsx
import '@shopify/ui-extensions/preact';
import { render } from 'preact';

export default function extension() {
  render(<Extension />, document.body);
}

function Extension() {
  const order = shopify.orderConfirmation.value;
  return <s-banner heading="Your setup is on its way">Order {order.number}</s-banner>;
}
```

### Shopify Bundles app vs a custom cart transform
**Shopify Bundles** is Shopify's free app for **fixed bundles and multipacks**: a bundle product listing component variants (up to 30), with component SKUs on the order. No code, but the price doesn't follow component prices and the shopper can't compose it.

A **custom cart transform** suits bundles the shopper builds or whose price depends on contents:
- **Expand:** the cart holds one "Pro Streaming Setup" line; `lineExpand` turns it into chair, desk and arm at checkout, with a `price.percentageDecrease`. Components usually live in a variant metafield such as `custom.component_reference` (`list.variant_reference`), and the parent is marked `requiresComponents`.
- **Merge:** the shopper adds parts; `linesMerge` collapses them into one line under a `parentVariantId`.

For Branch Play, curated setups could be fixed bundles; builder-made setups only need today's discount Function. Use a cart transform when the setup must appear as one line.

## Read
- [Function APIs](https://shopify.dev/docs/api/functions): the list, execution order, plan rules and limits.
- [Discount Function API](https://shopify.dev/docs/api/functions/latest/discount): targets, discount classes, operations and selection strategies.
- [Build a Discount Function](https://shopify.dev/docs/apps/build/discounts/build-discount-function): the end-to-end tutorial, including the GraphiQL activation step.
- [Test and debug Functions](https://shopify.dev/docs/apps/build/functions/test-debug-functions): `function run`, replay and logs.
- [Cart Transform Function API](https://shopify.dev/docs/api/functions/latest/cart-transform): `lineExpand`, `linesMerge`, `lineUpdate` and the plan note.
- [Checkout UI extensions](https://shopify.dev/docs/api/checkout-ui-extensions): targets, components and the Plus-only steps.
- [App distribution](https://shopify.dev/docs/apps/launch/distribution): public vs custom, and why the choice is permanent.
- [Scripts deprecation changelog](https://shopify.dev/changelog/shopify-scripts-will-be-deprecated-on-june-30-2026): the dates and the official replacement.

## Watch
- [Make the jump from Scripts to Functions | Editions.dev 2025](https://www.youtube.com/watch?v=WwzydDtrPU8) — ShopifyDevs, Jun 2025, ~35 min. Migration pathways and troubleshooting from people who moved Plus merchants off Scripts; useful for interview stories.
- [Complex Functions made simple | Editions.dev 2025](https://www.youtube.com/watch?v=xAhVm_vN_0w) — ShopifyDevs, Jul 2025, ~12 min. A fast tour of the newer Discount API and Function tooling.
- [Shopify Functions - New Discount Function | Discount API](https://www.youtube.com/watch?v=g1rtIUQzbkQ) — Stacking Context - Shopify Development Tutorials, Apr 2025, ~21 min. Scaffolding, discount classes and creating the discount; its API version is older than your CLI's.
- [How to customise CHECKOUT as a Shopify Developer with UI Extensions (Full beginner tutorial)](https://www.youtube.com/watch?v=VqrAqwhbZPA) — Bosidev | Shopify Developer, Dec 2025, ~35 min. Targets, settings, components and deployment, for Stretch 2.

## Exercises

### Warm-up (20 min)
1. Run `shopify app function run --help`, `shopify app function replay --help` and `shopify app generate extension --help`. Note the flags you'll need.
2. In PROGRESS.md, map each requirement to a Function API and a plan note: "5% off complete setups", "a setup shows as one line", "desks can't ship to PO boxes", "hide cash on delivery over $2,000".

**Done when:** the table is in PROGRESS.md with one API per row and a plan note for each.

### Build (2–3 h): 5% off complete setups
The learner runs every command; the dev store is `branch-play-demo.myshopify.com`.
1. Scaffold: `shopify app init --template none --name branch-play-functions` next to the course folder (not inside it), then generate the discount extension (`--template discount --flavor vanilla-js --name setup-discount`).
2. Add `write_discounts` to `[access_scopes] scopes` in `shopify.app.toml`.
3. Replace the input query with one that reads each line's `id`, `quantity`, the `_setup` attribute and `productType`, plus `discount.discountClasses`. Run `shopify app function typegen`.
4. Write the logic: group lines by `_setup`; a group is complete with at least one `Chair` and one `Desk` product type (match your catalog). Return one 5% `productDiscountsAdd` candidate per complete group, targeting all its lines, and no operations otherwise.
5. Write three input files in `tests/inputs/`: complete setup, chair only, two setups where one is complete. Build, then run `shopify app function run --input tests/inputs/complete-setup.json --export cart-lines-discounts-generate-run`.
6. Turn one input into a fixture with its expected output and run `npm test`.
7. Run `shopify app dev --store branch-play-demo.myshopify.com`, press `g`, and create the discount with `discountAutomaticAppCreate`.
8. Add a setup with your Module 7 builder, then check `/cart.js` and checkout.

**Done when:**
- `function run` returns one candidate for the complete setup and empty `operations` for chair-only; `npm test` passes.
- After a builder add, `/cart.js` shows a non-zero `total_discount` and checkout shows "Setup 5%".

<details><summary>Hint: the input file</summary>
`function run --input` takes the raw input, shaped exactly like your query's result: `{ "cart": { "lines": [ { "id": "gid://shopify/CartLine/1", "quantity": 1, "setup": { "value": "st-7f3a" }, "merchandise": { "product": { "productType": "Chair" } } } ] }, "discount": { "discountClasses": ["PRODUCT"] } }`. The template's `tests/fixtures/` wrap this in a `payload` with the expected output.
</details>

<details><summary>Hint: the mutation</summary>

```graphql
mutation {
  discountAutomaticAppCreate(automaticAppDiscount: {
    title: "Setup 5%"
    functionHandle: "setup-discount"
    discountClasses: [PRODUCT]
    startsAt: "2026-12-01T00:00:00Z"
    combinesWith: { orderDiscounts: false, productDiscounts: false, shippingDiscounts: true }
  }) {
    automaticAppDiscount { discountId }
    userErrors { field message }
  }
}
```
"Could not find Function" usually means `app dev` isn't running, the handle is wrong, or the scope is missing.
</details>

<details><summary>Hint: debugging a real cart</summary>
Watch the `app dev` terminal while you add to cart. Copy a run's log identifier and use `shopify app function replay --log <id> --watch` while you fix the code.
</details>

### Stretch (optional): a cart transform that expands a setup
1. Generate a `cart_transform` extension. Add `write_cart_transforms` (and `write_products` if you create products by API).
2. Create a "Pro Streaming Setup" product. Give its variant a `custom.component_reference` metafield (`list.variant_reference`) listing a chair, desk and monitor arm, and set the variant's `requiresComponents` to `true`.
3. Read the metafield in the input query; for each matching line, return `lineExpand` with one `expandedCartItems` entry per component and `price: { percentageDecrease: { value: 5 } }`.
4. Register it with `cartTransformCreate(functionHandle: "…")`.

**Done when:** adding the setup product shows one line in the cart and three component lines in checkout and on the order.

### Stretch 2 (optional): a Thank you page block
1. Generate a `checkout_ui` extension with the `preact` flavor and target `purchase.thank-you.block.render`.
2. Render a banner that says how many setup items were ordered and links to assembly guides.
3. In the checkout and accounts editor, add the block to the Thank you page, then place a test order.

**Done when:** the banner appears on the Thank you page of a test order.

<details><summary>Hint</summary>
`shopify.orderConfirmation.value` gives the order (with `number`); `shopify.lines.value` gives the lines.
</details>

## Check yourself

1. What replaced Shopify Scripts, and what happened on June 30, 2026?
<details><summary>Answer</summary>
Shopify Functions, or public apps where one fits. Scripts stopped executing that day (editing stopped April 15). Line item scripts map to Discount and Cart Transform, shipping to Delivery Customization and shipping discounts, payment to Payment Customization.
</details>

2. Where does a Function run, and what can't it do?
<details><summary>Answer</summary>
In Shopify's infrastructure, as Wasm, at a fixed target. No network (except the Enterprise-only fetch target), no state, hard limits. It reads only its input query and returns operations; a failed run is ignored.
</details>

3. Why Rust over JavaScript for Functions?
<details><summary>Answer</summary>
The 11 million instruction budget. Rust compiles to smaller, faster Wasm; JavaScript is fine for simple logic.
</details>

4. A Function deploys cleanly but no discount appears. What do you check?
<details><summary>Answer</summary>
That a discount points at the handle, is active and not future-dated, has the right classes and isn't blocked by combination rules. Then replay a real run.
</details>

5. Which checkout UI extensions need Plus?
<details><summary>Answer</summary>
Extensions on the Information, Shipping and Payment steps. Thank you and Order status page extensions work on all paid plans. The Checkout Branding API is also Plus only; the editor's basic branding isn't.
</details>

6. Shopify Bundles app or a custom cart transform for Branch Play setups?
<details><summary>Answer</summary>
Bundles for fixed, curated setups. A cart transform when the shopper composes it or it must show as one line. A discount Function alone when components can stay separate lines.
</details>

7. Custom or public distribution for Branch's in-house app, and why?
<details><summary>Answer</summary>
Custom: one Plus store or organization, no review, no billing. The choice is permanent, and custom apps with Functions need Plus, which Branch has.
</details>

## In the capstone
- **Setup discount stage.** The `setup-discount` Function gives complete setups 5% off, reading the `_setup` property written by the Horizon setup builder.
- **Setups as bundles.** The four curated setups (metaobjects) each get a bundle product expanded by a cart transform, so they show as one line in cart.
- **Checkout.** A Thank you page block thanks gamers by setup name; nothing touches the Plus-only steps until there's a reason.

## Proof for your portfolio
- [ ] The `branch-play-functions` repo with the discount extension, input files and fixtures, and a passing `npm test`.
- [ ] Screenshots: `function run` output for both inputs, the discount in the admin, and checkout showing "Setup 5%".
- [ ] In PROGRESS.md: the Scripts-to-Functions mapping in your words and one `function replay` debugging note.
