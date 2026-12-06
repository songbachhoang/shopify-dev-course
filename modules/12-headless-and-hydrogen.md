# Module 12: Headless — Storefront API and Hydrogen, and when not to use them

> **Time:** about 3 hours · **You'll build:** a Storefront API query for gaming products and their metafields, and a written headless decision · **Prerequisites:** Modules 5 and 10

## Why this matters

"Headless" means the storefront's pages are rendered by your own application, not by Shopify's Liquid theme, while Shopify still holds the products, cart and checkout. Product Builder postings at Shopify Plus brands often list "infrastructure decisions like headless" among the responsibilities, and it's a question executives ask because agencies pitch it. You need to know it well enough to prototype, and to explain in money-and-people terms whether a particular brand should do it. For a mid-size brand the honest answer is usually "not yet, and here's what would change my mind".

## Learning goals

- You can draw how a request flows through a Liquid store and through a headless one, and say where checkout lives in each.
- You can create a Headless channel storefront, explain public versus private tokens, and query products and metafields with the Storefront API.
- You can describe what Hydrogen and Oxygen are as of Hydrogen 2026-10, and what the Customer Account API adds.
- You can list what a team gives up by leaving Liquid: the theme editor, theme apps, built-in SEO and analytics, and simplicity.
- You can make and defend a headless recommendation for a specific brand.

## Concepts

### Two architectures

```
LIQUID STOREFRONT
shopper ─▶ Shopify ─▶ theme (Liquid + JSON templates) renders HTML ─▶ shopper
                         ▲ merchants edit in the theme editor; apps add blocks and embeds
           cart, checkout, accounts: Shopify

HEADLESS STOREFRONT
shopper ─▶ your app (React Router, Next.js…) on your hosting (Oxygen, Vercel…)
              │  GraphQL over HTTPS
              ├─▶ Storefront API: products, collections, metafields, metaobjects, cart
              └─▶ Customer Account API: sign-in, orders
           cart.checkoutUrl ─▶ Shopify checkout (same checkout, Functions and extensions as a Liquid store)
```

The key line is the last one. **Checkout stays on Shopify** either way. A headless build doesn't let you rebuild checkout; your discount Functions, checkout UI extensions and payment setup from Module 8 carry over unchanged.

### The Storefront API

The Storefront API is a public-facing GraphQL API for building shopping experiences. Every request is a POST to a versioned endpoint:

```
https://<store>.myshopify.com/api/2026-10/graphql.json
```

**Access comes in three forms:**

| Access | Header | Use |
|---|---|---|
| Tokenless | none | Products, collections, search, pages and the cart, with a query complexity cap of 1,000. No metafields, metaobjects, product tags or menus. |
| Public token | `X-Shopify-Storefront-Access-Token` | Browser and mobile code. Visible to anyone, so it only grants what you've allowed. |
| Private token | `Shopify-Storefront-Private-Token` | Server code only. Send the buyer's IP as `Shopify-Storefront-Buyer-IP` on requests made for a shopper, so bot protection doesn't block real customers. |

**Tokens come from the Headless channel.** Install the Headless sales channel, click **Add storefront**, and Shopify generates a public and a private token for that storefront. Each storefront has its own tokens; a store can have up to 100. Under **Storefront API permissions** you choose what the tokens can read (note that these permissions are shared across all storefronts). Private tokens can be rotated: generate a new one, update your apps, then revoke the old one. Shopify's Hydrogen channel creates storefronts and tokens the same way for Hydrogen apps on Oxygen.

**Metafields must be exposed.** Liquid can read any metafield. The Storefront API can read a metafield only if its definition allows storefront access: in the admin, open the definition under Settings → Custom data and turn on Storefront API access; in the Admin API it's `access: { storefront: PUBLIC_READ }`. Forgetting this is the most common reason a headless query returns `null` for a field you can see in the admin.

**Gotcha:** products are returned only if they're available on the sales channel the token belongs to. A product that shows on the Online Store but isn't published to the Headless channel simply isn't there.

A query reads like this:

```graphql
query GamingChairs {
  collection(handle: "gaming-chairs") {
    title
    products(first: 5) {
      nodes {
        title
        handle
        priceRange { minVariantPrice { amount currencyCode } }
        playStyle: metafield(namespace: "custom", key: "play_style") { type value }
        fitsDesks: metafield(namespace: "custom", key: "fits_desks") {
          references(first: 5) {
            nodes { ... on Product { title handle } }
          }
        }
      }
    }
  }
}
```

`value` is always a string (a list arrives as JSON text); `references` resolves product references in the same request. The cart works through mutations such as `cartCreate` and `cartLinesAdd`; the cart's `checkoutUrl` sends the shopper to Shopify's checkout. Market prices and languages come from the `@inContext(country: CA, language: EN)` directive.

### Hydrogen and Oxygen, as of late 2026

Hydrogen changed shape in October 2026. Know which one a tutorial is about:

- **Hydrogen 2026-10 and later** is a toolkit, the `@shopify/hydrogen` package, that adds Shopify commerce to the framework you already use. It provides a Storefront API client with typed `gql()` queries and caching, request handlers for the routes a storefront needs (the cart API, checkout and cart permalinks, URL redirects), stores for cart, product options, collection filters and predictive search, money formatting, Shopify analytics with consent handling, Shop Pay buttons and a Customer Account API client. React and Vue bindings sit on top. You own the UI, the styling, the SEO tags and the hosting.
- **Templates.** Shopify maintains a React Router template deployed to **Oxygen**, created from the Hydrogen channel in the admin (which sets up a GitHub repo and deploys on every push). Vercel maintains **Vercel Shop**, a Next.js template built on Hydrogen and deployed to Vercel, which reads from a Headless channel storefront. Other frameworks (Astro, Nuxt, SvelteKit, SolidStart) use the core package directly.
- **Getting started.** `npx @shopify/hydrogen@latest setup` installs the package into an existing project, or offers the React Router template in an empty folder. It also copies Hydrogen's agent skills into the project. Older guides use `npm create @shopify/hydrogen@latest`, which belongs to **Legacy Hydrogen** (2026-04 and earlier, a Remix/React Router starter); Shopify's docs keep that line under a separate "Legacy" section with a migration guide.
- **Oxygen** is Shopify's hosting for Hydrogen storefronts. Each deployment is an immutable snapshot with its own preview URL, private by default, and the GitHub integration deploys on push. Your ten most recent deployments per environment are always kept.

If you already know Next.js, Vercel Shop means a headless Shopify storefront is no longer a new framework to learn.

### The Customer Account API

Shopify's customer accounts (passwordless, Shopify-hosted sign-in) are the current account system, and the Customer Account API is how a headless store reads a signed-in customer's orders, addresses and metafields. It uses OAuth 2.0 with the authorization-code flow; public clients add PKCE. Two practical limits: the store must use the current customer accounts (Settings → Customer accounts), and callback URLs must be HTTPS, never `localhost`, so local development needs a tunnel or Hydrogen's local HTTPS mode. Single sign-on carries the shopper from your storefront into checkout and back.

### What you give up by leaving Liquid

This list is what an agency pitch leaves out:

| Liquid gives you, free | Headless means |
|---|---|
| The **theme editor**: merchandisers reorder sections, change copy and launch landing pages without a developer | A CMS (or metaobjects plus custom admin work) and a developer for most layout changes |
| **Theme app extensions**: reviews, SMS sign-up, bundles and loyalty apps drop in as blocks and embeds | Each app integrated by hand, through its API or JavaScript SDK, if it supports headless at all |
| **SEO plumbing**: sitemap, robots.txt, canonical URLs, hreflang, structured data filter, redirects | You build or wire each one (Hydrogen's handlers cover some, such as redirects) |
| **Analytics and Customer Events** wired automatically | Shopify analytics and consent wired in your app; pixels need the storefront's events |
| **Rollouts**: scheduled theme launches and A/B tests | Rollout experiments apply only to the online store; you bring your own testing and release tooling |
| **Hosting, caching, uptime** handled by Shopify | Your build pipeline, cache strategy, error monitoring and on-call |
| **Hiring pool** of Shopify theme developers and agencies | React or Next.js engineers who also learn Shopify's APIs |

And one thing it doesn't automatically fix: **speed**. A headless front end still has to load the reviews widget, the SMS pop-up, the consent banner and the ad pixels. If a product page is slow because of 178 third-party scripts, as one large furniture retailer's was when measured, moving the same scripts into a React app moves the problem rather than solving it.

### When headless is the right call

Headless earns its cost when at least one of these is true and the team can staff it:

- **Several front ends share one catalogue**: a web store, a native app, in-store kiosks or a showroom tablet. The Storefront API is the shared backend.
- **Content-led experiences** that a CMS models better than sections and blocks, with an editorial team already living in that CMS.
- **An interactive product the theme can't reasonably host**: a 3D room planner or a B2B space configurator with heavy client-side state.
- **A large in-house engineering team** that wants one stack (often Next.js) across products and will own hosting and on-call.

Middle paths often beat a full rebuild:

- Keep the Liquid store and build **one headless experience** (a configurator, a campaign microsite) as a separate app on a subdomain, using the same Storefront API and the same checkout.
- Inside a Liquid theme, call the Storefront API from JavaScript for one rich component.
- Embed products on a non-Shopify page with **Storefront Web Components** (custom HTML elements for product cards and a cart).

### A worked recommendation

Take a mid-size DTC furniture brand on Shopify Plus: tens of millions in revenue, a team of about seventy with a few developers plus agencies, separate stores per country, a merchandising team that uses the theme editor and a page builder app daily, and product pages slowed mainly by third-party scripts.

The recommendation: **stay on Liquid for now.** The measured slowness comes from scripts that a headless build would still load. The merchandisers' speed depends on the theme editor and apps a headless build would remove. The engineering capacity to run hosting, caching and on-call isn't there. Instead: run the script audit from Module 10 and set a performance budget; fix the LCP image; clean up product and bundle data; measure the conversion change. Revisit headless when a specific capability can't be built in Liquid, and even then start with one headless experience beside the Liquid store, not a rebuild.

Saying this well in an interview shows you weigh cost, team and evidence before technology.

## Read

- [Headless overview](https://shopify.dev/docs/storefronts/headless) — Shopify's map of the headless options and when to use each.
- [Storefront API reference](https://shopify.dev/docs/api/storefront) — read the authentication section: tokenless, public and private access, the buyer IP header and rate limits.
- [Manage Headless channels](https://shopify.dev/docs/storefronts/headless/building-with-the-storefront-api/manage-headless-channels) — creating storefronts, permissions and rotating tokens.
- [Retrieve metafields with the Storefront API](https://shopify.dev/docs/storefronts/headless/building-with-the-storefront-api/products-collections/metafields) — exposing definitions and querying them.
- [About Hydrogen](https://shopify.dev/docs/storefronts/headless/hydrogen) — the 2026-10 toolkit, its packages and templates.
- [Deploy a Hydrogen template](https://shopify.dev/docs/storefronts/hydrogen/getting-started/deploy-a-template) — React Router on Oxygen versus Vercel Shop, and where each gets its tokens.
- [Building with the Customer Account API](https://shopify.dev/docs/storefronts/headless/building-with-the-customer-account-api) — what it covers and how sign-in works.
- [Shopify/hydrogen on GitHub](https://github.com/Shopify/hydrogen) — the README is the clearest summary of what Hydrogen 2026-10 includes.

## Watch

- [Learning Shopify Hydrogen? - Why I'd stick with themes](https://www.youtube.com/watch?v=58LmqcOwbx8) — Code with Chris the Freelancer, Apr 2025, ~7 min. A theme developer's case against reaching for Hydrogen by default. Recorded before Hydrogen 2026-10, but the trade-offs he names haven't changed.
- [Migrating to Hydrogen: A conversation with Fast Growing Trees](https://www.youtube.com/watch?v=SL_VuzA44hA) — ShopifyDevs, Sep 2024, ~40 min. The other side: a large retailer explaining why it went headless and what it took. Listen for team size and the reasons that applied to them. Code details predate 2026-10.

## Exercises

### Warm-up (20 min): a tokenless query

1. In Terminal, from any scratch folder, save a query to a file:
   ```bash
   echo '{ products(first: 3) { nodes { title handle } } }' > products.graphql
   ```
   Then send it with no token. This is one command over three lines (the `\` at the end of a line continues it), so paste all three lines together. It needs `jq` (`brew install jq`):
   ```bash
   jq -n --rawfile q products.graphql '{query: $q}' \
     | curl -s -X POST "https://branch-play-demo.myshopify.com/api/2026-10/graphql.json" \
         -H "Content-Type: application/json" -d @- | jq
   ```
2. Add `metafield(namespace: "custom", key: "play_style") { value }` to the product fields and send it again.

**Done when:** the first query returns products (or a clear error you can explain), and you can say why the metafield query needs a token.

<details><summary>Hint</summary>

Tokenless access covers products and collections but not metafields, so expect the second query to fail or return nothing for that field. If even the first query fails, it may be the password-protected storefront or channel availability; the Build exercise uses a token.

</details>

### Build (1.5 h): a Headless storefront and a metafield query

1. In the admin, install the **Headless** sales channel, then **Add storefront** and name it "Course API". Open its Storefront API settings, check the permissions include products and metaobjects, and copy the **public** token.
2. Publish the gaming products to the Headless channel (bulk-edit sales channels in Products).
3. In Settings → Custom data → Products, give the `custom.play_style`, `custom.fits_desks` and `custom.tier` definitions Storefront API access.
4. Save the `GamingChairs` query from the Concepts section to `gaming.graphql`. In Terminal, in the same folder, put your public token in a variable for this window only. Replace `paste-your-token-here` with the token, and don't save it in any file you commit:
   ```bash
   export SF_TOKEN=paste-your-token-here
   ```
   Then send the query (one command over four lines; paste them together):
   ```bash
   jq -n --rawfile q gaming.graphql '{query: $q}' \
     | curl -s -X POST "https://branch-play-demo.myshopify.com/api/2026-10/graphql.json" \
         -H "Content-Type: application/json" \
         -H "X-Shopify-Storefront-Access-Token: $SF_TOKEN" -d @- | jq
   ```
5. Run the same query in a GraphQL explorer to get autocomplete: Shopify's GraphiQL app (installed from the [Storefront API GraphiQL page](https://shopify.dev/docs/storefronts/headless/building-with-the-storefront-api/api-exploration/graphiql-storefront-api)) or any GraphQL client pointed at your endpoint and token. Add `tier` and the first variant's `id` and `availableForSale`.
6. Stretch the query into a cart: run `cartCreate` with that variant ID and open the returned `checkoutUrl`.

**Done when:** a single request returns gaming chairs with their play style, tier and the desks they fit, and the `checkoutUrl` opens Shopify's checkout with the chair in it (enter the storefront password first if the store asks).

<details><summary>Hint</summary>

A `null` metafield usually means the definition doesn't allow storefront access. Empty `nodes` usually means the products aren't on the Headless channel. `play_style` is a list, so `value` is a JSON string such as `["Competitive","Streaming"]`; parse it on the client. `cartCreate` takes `input: { lines: [{ merchandiseId: "gid://shopify/ProductVariant/…", quantity: 1 }] }`.

</details>

### Write (30 min): your headless recommendation

In `PROGRESS.md`, write a half-page recommendation for a brand like the one in "A worked recommendation": what you'd do now, what evidence would change your mind, and what a first headless step would look like if it came to that. Use numbers from your Module 10 exercises.

**Done when:** someone non-technical could read it and understand the decision and its cost.

### Stretch (optional): Hydrogen locally, one collection

1. Check Node: the React Router template needs Node 22 (22.22 or later) or 24.
2. In an empty folder, run `npx @shopify/hydrogen@latest setup` and accept the React Router template.
3. Copy `.env.example` to `.env`, uncomment `MOCK_SHOP=1`, run `npm run dev`, and open the local URL it prints. You're looking at mock.shop's demo catalogue.
4. Point it at your store: in `.env`, remove `MOCK_SHOP`, set `PUBLIC_STORE_DOMAIN=branch-play-demo.myshopify.com` and `PRIVATE_STOREFRONT_API_TOKEN` to your storefront's **private** token. Restart and open `/collections/all-gaming`.
5. In `app/routes/collections.$handle.tsx`, add the `play_style` metafield to the product query and show it on each card.

**Done when:** your local Hydrogen app renders the `all-gaming` collection from your dev store, with play style on each product card, and `.env` is not committed.

<details><summary>Hint</summary>

The template's queries are typed with `gql()`; after changing a query, run `npm run typecheck` to catch mistakes. `/account` needs Customer Account API credentials and HTTPS, so leave it alone. If the setup command's prompts differ from these steps, follow the template's README in the generated folder: Hydrogen's tooling moves fast.

</details>

## Check yourself

<details><summary>1. What's the difference between the public and private Storefront API tokens?</summary>

Answer: The public token goes in browser or app code (`X-Shopify-Storefront-Access-Token`) and is visible to anyone, so it only reads what the storefront's permissions allow. The private token (`Shopify-Storefront-Private-Token`) is for server code only, and server requests made for a shopper should forward the buyer's IP so Shopify's bot protection treats them correctly. Both come from a Headless (or Hydrogen) channel storefront and can be rotated.

</details>

<details><summary>2. If we go headless, do we rebuild checkout?</summary>

Answer: No. The headless app builds the cart with the Storefront API and sends the shopper to `checkoutUrl`, Shopify's checkout. Functions, checkout UI extensions, payments and Shop Pay all work as they do for the Liquid store.

</details>

<details><summary>3. A metafield shows in Liquid but comes back null from the Storefront API. Why?</summary>

Answer: Its definition doesn't allow storefront access. Liquid can read every metafield; the Storefront API only reads definitions with storefront access set to public read. Also check the product is available on the Headless channel.

</details>

<details><summary>4. Our product pages are slow. Should we go headless?</summary>

Answer: Not for that reason alone. First find out why they're slow. If it's third-party scripts and heavy images, a headless build would still load the same scripts. Fix those on Liquid, measure field LCP and INP and conversion, and consider headless only for capabilities Liquid can't provide.

</details>

<details><summary>5. What does a merchandising team lose if the store goes headless?</summary>

Answer: The theme editor for layout and landing pages, drop-in theme app blocks and embeds, Rollouts for scheduled launches and tests, and the SEO and analytics plumbing that comes free with themes. Each has to be replaced with a CMS, custom integrations or developer time.

</details>

<details><summary>6. What is Hydrogen today?</summary>

Answer: Since 2026-10, a toolkit (`@shopify/hydrogen`) that adds Shopify's Storefront API client, cart, product and collection logic, analytics and customer accounts to a framework you choose. Shopify maintains a React Router template on Oxygen, its hosting; Vercel maintains a Next.js template. Earlier versions are maintained as Legacy Hydrogen.

</details>

## In the capstone

- The capstone stays on Liquid, on purpose. Put your written recommendation from this module in the reasoning page of the case study ([Capstone](../capstone.md#stage-9-case-study-pages) Stage 9).
- The `fits_desks` reference query is a good proof that the capstone's data model is API-ready: the same metafields could power a native app or an in-store tablet without re-entering data.
- If you want a headless piece in the demo, make it a small one: a Storefront API-powered "setup finder" that returns setups by play style, linked from the Liquid store and ending in the same checkout.

## Proof for your portfolio

- [ ] Commit `gaming.graphql` and a short script that runs it (token read from an environment variable, never committed).
- [ ] Screenshot of the JSON response showing play style and `fits_desks` resolved to products.
- [ ] `PROGRESS.md`: the half-page headless recommendation.
- [ ] Optional: a screenshot of the local Hydrogen app rendering `/collections/all-gaming`, with the commit of the metafield change.
