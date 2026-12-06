# Shopify theme and Plus development: a self-directed course

A practical curriculum for learning Shopify development by building, from a first Liquid tag to Shopify Functions, analytics pixels and a CI-gated release workflow. It ends with a capstone: a full product category built on a Shopify Plus development store.

I put this course together to teach myself Shopify. Every module has reading from Shopify's own docs, a video where the topic is easier to watch than read, exercises with a visible "done when" check, interview-style questions, and a list of evidence to keep. [PROGRESS.md](PROGRESS.md) is the dated record of what I've actually built.

## How it works

Each module follows the same shape:

| Part | What it's for |
|---|---|
| **Why this matters** | What the skill unlocks on a real brand team |
| **Learning goals** | What you can do afterwards |
| **Concepts** | The teaching, with real code and real files from the course themes |
| **Read / Watch** | Official docs, plus checked videos where they help |
| **Exercises** | Warm-up, build and stretch, each with a "done when" check and hidden hints |
| **Check yourself** | Questions an interviewer could ask, answers hidden |
| **In the capstone** | Where the skill shows up in the final project |
| **Proof for your portfolio** | What to commit, screenshot or log |

## The setup

| Piece | Where | Used for |
|---|---|---|
| Development store | `branch-play-demo.myshopify.com` (free, Plus plan, password-protected) | Everything |
| Sandbox theme | [course-theme/](course-theme/), from Shopify's Skeleton theme | Exercises: learning by building from almost nothing |
| Capstone theme | [Horizon 4.5.0](https://github.com/Shopify/horizon/tree/c531fd5bb8904e7f871c308b15c64a7cb0de8e20), cloned into a private `branch-theme/` folder | The capstone: production patterns on Shopify's flagship theme |
| Shopify CLI | `shopify` 5.2.1 | Previews, pushes, checks, apps |

Only one `shopify theme dev` can run against the store at a time, because they share the development theme. Stop one preview before starting the other.

## Running the commands

Every grey box marked as a shell command is something you type into **Terminal** (on a Mac: Applications → Utilities → Terminal).

The commands assume the course is cloned into your home folder as `shopify-course`:

```bash
git clone https://github.com/songbachhoang/shopify-dev-course.git ~/shopify-course
```

If yours lives somewhere else, replace `~/shopify-course` with that path wherever it appears.

- **One box is one command.** Copy it, paste it into Terminal, press Return, and wait for the prompt (the line ending in `%`) to come back before the next one.
- **Check which folder you're in first.** Most commands only work inside a project folder. The text before each box says which folder, and `pwd` prints the one you're in now.
- **Text after `#` is not part of a command.** The course doesn't put comments inside command boxes, because zsh (the Mac's shell) passes a pasted `#` to the command instead of ignoring it.
- **Commands that keep running** (`shopify theme dev`, `shopify app dev`) take over that Terminal window until you press Ctrl+C. Open a second window for anything else.
- **A browser window may open.** The first command that talks to the store asks you to sign in to Shopify. Finish that in the browser, then come back to Terminal.

## Modules

| # | Module | Time | You'll build |
|---|---|---|---|
| 0 | [Setup and workflow](modules/00-setup-and-workflow.md) | 2 h | A sandbox theme running locally, pushed, checked and in Git |
| 1 | [How Shopify thinks](modules/01-how-shopify-thinks.md) | 1.5 h | Your first product; a page change made in a JSON template |
| 2 | [Liquid fundamentals](modules/02-liquid-fundamentals.md) | 4–5 h | Snippets with real logic: sale prices, loops, a free-shipping message |
| 3 | [Theme architecture in depth](modules/03-theme-architecture.md) | 4–5 h | A merchant-editable section with theme blocks and presets |
| 4 | [Build the core pages from scratch](modules/04-build-a-theme-from-scratch.md) | 6–8 h | Product, collection, cart, header and search pages in the sandbox |
| 5 | [Custom data: metafields and metaobjects](modules/05-custom-data.md) | 4–5 h | The capstone's data model, rendered on product pages |
| 6 | [Collections, navigation, search and filtering](modules/06-collections-navigation-search.md) | 4–5 h | A filter sidebar and a two-level mega menu |
| 7 | [JavaScript in themes](modules/07-javascript-in-themes.md) | 5–6 h | A setup builder that adds a whole setup to the cart in one call |
| 8 | [Apps, Shopify Functions and checkout](modules/08-apps-functions-checkout.md) | 6–8 h | A discount Function for bundles, tested on the dev store |
| 9 | [Analytics, Customer Events and Web Pixels](modules/09-analytics-and-pixels.md) | 3 h | A custom pixel receiving the theme's own events |
| 10 | [Performance, SEO and accessibility](modules/10-performance-seo-accessibility.md) | 4–5 h | A measured Lighthouse improvement, structured data, a keyboard audit |
| 11 | [Shipping like a team](modules/11-shipping-like-a-team.md) | 3–4 h | Theme Check in CI and a preview theme per pull request |
| 12 | [Headless: Storefront API and Hydrogen](modules/12-headless-and-hydrogen.md) | 2–3 h | A Storefront API query, and a clear view of when headless is worth it |
| ★ | [Capstone: Branch Play](capstone.md) | 4–6 sessions | A full gaming category on Shopify Plus |

About 55–70 hours in all. Modules 0–3 come first; after that, 4–7 can go in order or alongside the capstone stages they feed.

## Also here
- [PROGRESS.md](PROGRESS.md): the learning log.

Shopify, Horizon and Skeleton belong to Shopify. The sandbox theme in [course-theme/](course-theme/) is Skeleton, under its own [licence](course-theme/LICENSE.md). The capstone concept is unofficial and not affiliated with any brand it mentions.
