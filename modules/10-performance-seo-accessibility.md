# Module 10: Performance, SEO and accessibility

> **Time:** about 5 hours · **You'll build:** a measured LCP fix, hand-written Product JSON-LD and a keyboard-audited product page in the sandbox · **Prerequisites:** Modules 4 and 7

## Why this matters

Conversion, average order value and site speed are what a brand's storefront team is judged on. Speed, search visibility and accessibility touch every visitor, and are mostly decided in theme code. One large furniture retailer's product page, measured once on a fast desktop connection, loaded 178 scripts from about 30 outside services and painted its main image after roughly 4.4 seconds. That's one measurement, not a field average, but it shows the work: measure properly, fix what belongs in the theme, and bring evidence to the app-and-tag conversation.

## Learning goals

- You can explain LCP, INP and CLS, their thresholds, and lab data (Lighthouse) versus field data (the Web Performance dashboard).
- You can render the main product image so the browser fetches it first and at the right size.
- You can count and classify third-party scripts, and say which ones the theme controls.
- You can write and validate JSON-LD, and you know what Shopify generates for SEO on its own.
- You can audit a page with only the keyboard and fix the common WCAG 2.2 AA failures.

## Concepts

### Core Web Vitals

Google's Core Web Vitals measure real visits and are judged at the 75th percentile: three in four visits must meet the "good" line.

| Metric | Measures | Good | Poor |
|---|---|---|---|
| **LCP**, Largest Contentful Paint | When the biggest element above the fold (usually the main image) finishes painting | ≤ 2.5 s | > 4 s |
| **INP**, Interaction to Next Paint | How long the page takes to respond visually to a tap, click or key press | ≤ 200 ms | > 500 ms |
| **CLS**, Cumulative Layout Shift | How much content jumps while loading | ≤ 0.1 | > 0.25 |

Two kinds of data:

- **Field data** is real shoppers. Shopify's **Web Performance dashboard** shows a summary on the Online Store → Themes page, with full reports under Analytics → Reports (search for `:` to list them). It reports all three vitals at the 75th percentile, by page type. **Gotcha:** it needs real visitors, and Shopify says you must turn off the storefront password to populate it, so your dev store's dashboard will stay empty. Here you'll use lab data; on the job, field data comes first.
- **Lab data** is one simulated visit. **Lighthouse** (Chrome DevTools, or PageSpeed Insights) loads the page on a throttled mobile profile. Nobody clicks, so it can't measure INP; its **Total Blocking Time** rises with the same long JavaScript tasks that hurt INP. Shopify's Theme Store asks for an average Lighthouse performance score of at least 60 across home, product and collection pages.

Lighthouse scores vary between runs: take the median of three, and treat the score as a regression alarm, not the goal.

### Where the time goes

```
Liquid renders HTML (time to first byte)
  └─ <head>: CSS, fonts, scripts      ← anything render-blocking delays all of it
       └─ main image request           ← LCP: found early? right size? high priority?
            └─ app and tag scripts run ← INP/TBT: long tasks on the main thread
                 └─ late widgets, banners, images without dimensions ← CLS
```

### Images: `image_url` and `image_tag`

Render storefront images through these two filters. `image_url` asks the CDN for a resized file; `image_tag` writes `width` and `height` (no layout shift), a `srcset` and `alt` text.

```liquid
{{
  product.featured_media
  | image_url: width: 1600
  | image_tag:
    widths: '400, 600, 800, 1200, 1600',
    sizes: '(min-width: 750px) 50vw, 100vw',
    loading: 'eager',
    fetchpriority: 'high'
}}
```

- `widths` is the menu of files; `sizes` tells the browser how wide the image is on screen so it picks the right one. Without `sizes` the browser assumes full viewport width and often downloads twice the bytes.
- **Never lazy-load the LCP image**; give it `fetchpriority: 'high'`. Lazy-load images below the fold. `image_tag` lazy-loads images in sections further down the page by default, but it can't know which image is your LCP.
- `preload: true` on `image_tag` adds an HTTP `Link: rel=preload` header. One image at most.
- Use a real `<img>` for heroes, not a CSS background (found late), and don't fade the LCP image in.

Horizon does this properly. [snippets/product-media.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/product-media.liquid) gives the first gallery item `fetchpriority: 'high'` (callers pass `is_main_product_media: forloop.first`), and [snippets/util-product-media-sizes-attr.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/util-product-media-sizes-attr.liquid) exists only to compute an accurate `sizes`. Skeleton's [snippets/image.liquid](../course-theme/snippets/image.liquid), by contrast, requests the image at its original width when no width is passed: a 4000-pixel photo arrives as a 4000-pixel file.

### Fonts

Font picker fonts come from Shopify's CDN. `font_face` writes the `@font-face` rule (pass `font_display: 'swap'` so text shows in a fallback first) and `font_url` returns the woff2 URL. Preload one or two critical files at most, above `content_for_header`. Dawn does it like this, switching off one Theme Check rule on purpose:

```liquid
{%- unless settings.type_body_font.system? -%}
  {% comment %}theme-check-disable AssetPreload{% endcomment %}
  <link rel="preload" as="font" href="{{ settings.type_body_font | font_url }}" type="font/woff2" crossorigin>
  {% comment %}theme-check-enable AssetPreload{% endcomment %}
{%- endunless -%}
```

### JavaScript: yours and everyone else's

**Theme JavaScript.** Load it with `defer` or as a module; a plain `<script src>` in the head blocks parsing, and Theme Check's `ParserBlockingScript` fails it. Load heavy features on interaction with `import()`. Horizon declares its modules once in [snippets/scripts.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/scripts.liquid), with an import map and low-priority `modulepreload` hints.

**Apps and tags** make up most of the script count on a busy brand store. They arrive three ways:

1. **App embeds and app blocks** (theme app extensions), toggled in the theme editor under App embeds. Visible and removable.
2. **Code pasted into the theme** by an agency or an old app. It survives the app's uninstall. Search the theme for outside domains to find it.
3. **Pixels and tags** through Customer Events (web pixels run sandboxed, off the main page) or a tag manager that loads more tags.

The theme controls the first two directly and the third by policy. A script audit is a table: host, purpose, owner, how it loads, cheaper option. A **performance budget** ("no new third-party host on the product page without removing one") turns it into a rule.

**Gotcha:** "speed booster" apps that delay every script until first scroll can raise a Lighthouse score while making real interaction worse; Shopify's docs warn about them. Judge by field data.

### Theme Check and Liquid speed

Recommended Theme Check rules that catch performance mistakes: `ParserBlockingScript` (error), `ImgWidthAndHeight` (error; missing dimensions cause CLS), `RemoteAsset` (assets off Shopify's CDN), `AssetPreload`, `CdnPreconnect` and `PaginationSize`. Two size checks are off by default:

```yaml
# .theme-check.yml
extends: theme-check:recommended

AssetSizeJavaScript:
  enabled: true
  severity: warning
  thresholdInBytes: 10000
```

Liquid render time is the start of LCP. Avoid nested product loops, move metafield lookups out of loops, and `assign` a filtered list once. `shopify theme profile --url /products/<handle>` profiles one page's Liquid render.

### SEO in the theme

Module 4 covered `page_title`, `page_description` and `canonical_url` in [snippets/meta-tags.liquid](../course-theme/snippets/meta-tags.liquid). This module adds structured data and what Shopify generates.

**Structured data.** JSON-LD is a `<script type="application/ld+json">` block describing the page in schema.org terms.

- **Product:** `{{ product | structured_data }}` outputs a `Product`, or a `ProductGroup` with its variants. It takes no parameters. If you need more (review ratings, say), write your own and output only one.
- **Organization:** Horizon writes it by hand in [sections/header.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/sections/header.liquid), with `| json` on every value so quotes can't break the JSON.
- **BreadcrumbList:** write it yourself. On a product page, `collection` is only set when the shopper arrived through a `/collections/.../products/...` URL, so guard it with `{% if collection %}`.
- **FAQPage:** valid schema, but Google stopped showing FAQ rich results in Search on 7 May 2026. Don't promise FAQ snippets.

```liquid
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "BreadcrumbList",
    "itemListElement": [
      { "@type": "ListItem", "position": 1, "name": {{ collection.title | json }}, "item": {{ request.origin | append: collection.url | json }} },
      { "@type": "ListItem", "position": 2, "name": {{ product.title | json }}, "item": {{ request.origin | append: product.url | json }} }
    ]
  }
</script>
```

**What Shopify generates.**

- **`/sitemap.xml`**: automatic, covering published products, collections, pages and blog posts.
- **`/robots.txt`**: generated. To change it, add `templates/robots.txt.liquid`, loop over `robots.default_groups` to keep Shopify's rules, and add yours inside the loop. Save the current output before publishing.
- **hreflang**: with Shopify Markets, Shopify adds the tags automatically through `content_for_header`. Brands that run separate stores per country (a .com and a .ca, say) don't get each other's hreflang for free; worth checking on a live site before proposing anything.
- **URL redirects**: Content → Menus → URL redirects, or CSV import. A redirect only fires when the old URL would 404. Changing a product handle offers to create one.

### Accessibility: WCAG 2.2 AA in a theme

WCAG 2.2 AA is the usual bar (Ontario's AODA cites WCAG 2.0 AA; 2.2 is current). Most failures live in the theme:

- **Keyboard.** Every control reachable with Tab and usable with Enter or Space. Dropdowns need `aria-expanded` and Esc to close ([blocks/_header-menu.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/_header-menu.liquid)).
- **Drawers and modals.** Focus moves in on open, stays inside, Esc closes, focus returns to the opener. A native `<dialog>` opened with `showModal()` gives you most of this.
- **Focus visible.** Style `:focus-visible`; never remove outlines without a replacement. New in 2.2: the focused element must not be hidden behind a sticky header or cookie banner.
- **Skip link** to main content: Horizon's [snippets/skip-to-content-link.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/skip-to-content-link.liquid).
- **Names and labels.** Every input has a label; variant options read best as a `<fieldset>` with a `<legend>`. Icon-only links (cart, account) need screen-reader text.
- **Alt text** that describes the product; `alt=""` for decoration.
- **Contrast** 4.5:1 for body text, 3:1 for large text, icons and input borders.
- **Announcements.** When add-to-cart updates a drawer or count, announce it. Horizon's [blocks/buy-buttons.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/blocks/buy-buttons.liquid) keeps a visually hidden `role="status"` live region that its JavaScript writes into.
- **Motion.** Wrap animation in `@media (prefers-reduced-motion: no-preference)`, as Horizon's [snippets/cart-drawer.liquid](https://github.com/Shopify/horizon/blob/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/snippets/cart-drawer.liquid) does.
- **Target size.** WCAG 2.2 AA asks for 24 × 24 CSS pixels; Shopify's theme guidance asks for 44 × 44 on primary controls.

Automated audits (Lighthouse, axe, WAVE) catch only part of this; the keyboard test catches much of the rest.

## Read

- [Performance best practices for Shopify themes](https://shopify.dev/docs/storefronts/themes/best-practices/performance) — the full checklist: scripts, images, fonts, Liquid, testing.
- [image_tag filter](https://shopify.dev/docs/api/liquid/filters/image_tag) — `widths`, `sizes`, `preload` and the default lazy loading.
- [Web Vitals](https://web.dev/articles/vitals) — Google's definitions and thresholds, with links to each metric.
- [structured_data filter](https://shopify.dev/docs/api/liquid/filters/structured_data) — what it outputs and when to write your own.
- [Theme SEO: robots.txt](https://shopify.dev/docs/storefronts/themes/seo/robots-txt) and [hreflang](https://shopify.dev/docs/storefronts/themes/seo/hreflang) — the two things themes can override.
- [Accessibility best practices for Shopify themes](https://shopify.dev/docs/storefronts/themes/best-practices/accessibility) — concrete rules for menus, drawers, forms and contrast.
- [WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref/) — filter to level AA; keep it open during the audit.

## Watch

- [Performance on Shopify: A New Web Performance Dashboard Using Real User Data](https://www.youtube.com/watch?v=ChRW3GmY1Ik) — Liquid Weekly, Feb 2024, ~57 min. Two people from Shopify explain why the admin moved from a Lighthouse score to real-user Core Web Vitals. The first 20 minutes cover the reasoning.
- [Optimizing INP: A deep dive](https://www.youtube.com/watch?v=cmtfM4emG5k) — Chrome for Developers, Apr 2024, ~28 min. Not Shopify-specific: how to find a slow interaction in the DevTools Performance panel, which is how you'd trace a slow add-to-cart or variant change.

## Exercises

Run the sandbox (`shopify theme dev --store branch-play-demo.myshopify.com --path course-theme --port 9293`) and work on a branch: `git switch -c module-10`.

### Warm-up (30 min): read a page like an auditor

1. Open a product page in the preview. In DevTools → Network, disable cache, reload, filter by JS and note the count.
2. In the Console, list the script hosts:
   `[...new Set([...document.scripts].map(s => s.src && new URL(s.src).host).filter(Boolean))]`
3. Record a reload in the Performance panel and find the LCP element.

**Done when:** you have a three-line note: script count, hosts, LCP element.

<details><summary>Hint</summary>

On a bare dev store most hosts are Shopify's own (CDN, storefront scripts from `content_for_header`). That's the baseline; on a real store, everything above it was added by someone.

</details>

### Build 1 (1–1.5 h): Lighthouse before and after an LCP fix

1. In an incognito window, open the preview, enter the store password, and go to a product with several large images. Run Lighthouse (Mobile; Performance and Accessibility) three times. Put the median score, LCP, TBT and CLS in `PROGRESS.md`.
2. Make the image snippet accept `loading`, `fetchpriority`, `sizes` and `widths` and pass them to `image_tag`. Update its `{% doc %}` block.
3. In the product section (as you left it in Module 4), make the first image eager with high priority, the rest lazy, give every image a realistic `sizes`, and cap requests at about 1600 pixels wide.
4. Run `shopify theme check --path course-theme` and fix anything new.
5. Re-run Lighthouse three times. In View Source, confirm the first `<img>` has `fetchpriority="high"` and a `srcset`.

**Done when:** Theme Check passes, only the first product image is eager and high priority, and `PROGRESS.md` has a before/after table.

<details><summary>Hint</summary>

Passing a parameter that isn't in a snippet's `{% doc %}` block makes Theme Check report `UnrecognizedRenderSnippetArguments`. Add each as `@param {string} [loading] - ...`. In the loop, `forloop.first` marks the first image. For `sizes`, ask how wide the gallery column really is on desktop and on mobile.

</details>

<details><summary>Hint: the score barely moved?</summary>

A dev store page carries little else, so the score may move only a few points. Compare LCP and the first image's bytes in the Network panel instead.

</details>

### Build 2 (1 h): hand-written Product JSON-LD, validated

1. View source on a product page and copy the JSON-LD that `structured_data` prints. Paste it into the [Schema Markup Validator](https://validator.schema.org/). Note its type and fields.
2. Create `snippets/product-json-ld.liquid` with your own `Product`: name, description, image, brand (`product.vendor`), SKU, and one `Offer` per variant with price, `priceCurrency`, availability and URL. Add `aggregateRating` only when a `reviews.rating` metafield exists.
3. Render it on product pages and remove the filter output, so there's exactly one Product block.
4. Validate in the Schema Markup Validator and Google's [Rich Results Test](https://search.google.com/test/rich-results) (use the Code tab; the store's password blocks the URL tab).
5. In `PROGRESS.md`, write three sentences: what the filter gave, what yours adds, which you'd ship on a large catalogue and why.

**Done when:** both validators show zero errors, and the page source has exactly one Product or ProductGroup.

<details><summary>Hint</summary>

`| json` on every string, never hand-typed quotes. Liquid prices are in cents: `variant.price | divided_by: 100.0`. Availability is a URL such as `https://schema.org/InStock`. `variant.url` includes `?variant=`; prefix `request.origin`. `image_url` returns `//cdn...`, so prepend `https:` as Horizon's header does.

</details>

### Build 3 (1 h): keyboard-only audit and fixes

1. Without the mouse, go from the home page to a product, pick a variant, change quantity, add to cart and reach the cart.
2. Note every failure: invisible focus, nothing announced, an unnamed control, a trap. Check those controls in DevTools → Elements → Accessibility and run Lighthouse's accessibility audit.
3. Fix at least: a skip link in `layout/theme.liquid`; accessible names for the cart and account icon links in [sections/header.liquid](../course-theme/sections/header.liquid); a label on the quantity input; a visible `:focus-visible` style; and, if Module 7's add-to-cart doesn't announce itself, a `role="status"` live region.
4. Repeat the keyboard run.

**Done when:** the run completes with focus always visible, every control has a name in the accessibility tree, and Lighthouse accessibility is 100 on the product page.

<details><summary>Hint</summary>

You need a "visually hidden" style: text that's in the accessibility tree but not on screen. Horizon defines `.visually-hidden` in `assets/base.css`. Put label text in `locales/en.default.json` and print it with the `t` filter.

</details>

### Stretch (optional): measure a real competitor page

1. Pick a DTC furniture brand's office chair page. Use a fresh incognito window, decline non-essential cookies, disable cache.
2. Count scripts and hosts with the warm-up snippet; run Lighthouse Mobile three times.
3. Group hosts by job (reviews, email/SMS, ads, analytics, chat, testing, consent, other) and mark which could load later.

**Done when:** `PROGRESS.md` has the host table, the median LCP and your first three proposals, labelled with date, device and network.

## Check yourself

<details><summary>1. Lighthouse says 45 but the Web Performance dashboard shows good LCP. Which do you believe?</summary>

Answer: The dashboard: it's real shoppers at the 75th percentile, which is what Google uses and customers feel. Lighthouse is one throttled lab run, useful for spotting what a PR changed. I'd still read its diagnostics, because long tasks behind a high TBT often hurt INP on slower phones.

</details>

<details><summary>2. How do you make the main product image load fast in Liquid?</summary>

Answer: `image_url` plus `image_tag` with a `widths` list and an accurate `sizes`; `loading: 'eager'` and `fetchpriority: 'high'` on that one image; lazy-load the rest; a real `<img>`, not a background; no fade-in; nothing render-blocking in front of it.

</details>

<details><summary>3. A product page loads 178 scripts from 30 hosts. Where do you start?</summary>

Answer: List every host with owner, purpose and cost (main-thread time, blocking or not). Remove what nobody owns, merge duplicates onto one vendor, defer or load on interaction, and agree a budget so it doesn't creep back. Then watch field LCP and INP and conversion over the next weeks. It's mostly a conversation with marketing and sales, backed by data.

</details>

<details><summary>4. Does Shopify output Product structured data? When would you write your own?</summary>

Answer: Yes, `{{ product | structured_data }}` gives `Product` or `ProductGroup`. It has no options, so I'd write my own when I need extra fields such as ratings from the reviews app. One or the other, never both, validated with the Rich Results Test.

</details>

<details><summary>5. What do you check first in a keyboard audit of a cart drawer?</summary>

Answer: The opener says what it does; focus moves into the drawer and can't wander behind it; Esc closes it and focus returns to the opener; quantity buttons have names that include the product; changes are announced through a live region.

</details>

## In the capstone

- **[Capstone](../capstone.md#stage-8-speed-and-seo) Stage 8 (Speed and SEO):** apply the LCP pattern to the Branch Play landing hero and gaming collection grid in `branch-theme/`, keeping Horizon's own `fetchpriority` logic. Target mobile Lighthouse 90+ on landing, collection and product pages, numbers written down.
- Add `BreadcrumbList` JSON-LD to gaming collection and product pages. Treat the chair fit check's FAQ as content for shoppers, not a rich-result play.
- Keyboard-audit the setup builder and chair fit check: every option labelled, "3 items added" announced.
- Use the stretch exercise's host table as the script-audit slide in the demo.

## Proof for your portfolio

- [ ] `PROGRESS.md`: before/after Lighthouse table (mobile, median of three) with the commit hash of the fix.
- [ ] Commit: image snippet and product section changes, Theme Check passing.
- [ ] Commit: `snippets/product-json-ld.liquid`, plus a Rich Results Test screenshot with zero errors.
- [ ] Commit: keyboard fixes, with a short list of what you found.
- [ ] Optional: the dated competitor host table.
