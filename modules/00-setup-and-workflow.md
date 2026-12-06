# Module 0: Setup and workflow

> **Time:** about 3 hours · **You'll build:** a version-controlled sandbox theme that runs locally, lives on the store as "Course sandbox", passes Theme Check and has a named CLI environment · **Prerequisites:** none (you already have the dev store and Shopify CLI)

## Why this matters
Every later module assumes you can edit a theme on your laptop, see it on a real store in seconds, and ship it without overwriting someone else's work. On a Shopify Plus brand team the theme is shared by developers, merchandisers editing in the theme editor, and apps injecting their own blocks. The workflow you set up here (CLI, Git, Theme Check, environments) is what keeps those three from stepping on each other.

## Learning goals
- You can explain the difference between a free development store and a paid merchant trial, and create the right one.
- You can run `shopify theme dev` against a password-protected store and know which password it wants.
- You can name the three theme roles (live, unpublished, development) and move code between them with `push`, `pull`, `publish` and `share`.
- You can run Theme Check locally and read its output.
- You can explain "editor drift" and at least two ways teams keep a Git repo and the store in sync.
- You can define a CLI environment in `shopify.theme.toml` and use it with `-e`.

## Concepts

### Development stores, and the trap we hit
A **development store** (dev store) is a free store for building and testing. You create one in the **Dev Dashboard** (`dev.shopify.com` → Stores → Create store → Dev) or from the CLI:

```bash
shopify store create dev --name "Branch Play demo" --plan plus --country CA
```

`--plan` accepts `basic`, `grow`, `advanced` or `plus`, so you can test Plus-only features such as B2B and checkout UI extensions in the main checkout steps for free. Dev stores have hard limits: they can't take real payments (use Shopify's test payment gateway or a provider's test mode), they can't be transferred to a client, they can't be turned into a production store, and an organization can have at most 250.

**Gotcha: "Create new store" in admin.shopify.com is not a dev store.** The store switcher in the merchant admin has a "Create new store" button. It starts a normal merchant store on a free trial that then rolls into a paid plan ($1/month for the intro period, then Basic). That is what happened the first time on this course. The test: in the store's admin, **Settings → Plan** should say it's a development store with no trial countdown. If you see a trial banner, you're on the wrong kind of store.

**Dev stores are always password-protected.** You can't remove the password page. There are two different passwords, and people mix them up:

| Password | What it unlocks | Where you find it |
|---|---|---|
| Your Shopify login | The admin, and CLI authentication (browser sign-in) | Your account |
| **Storefront password** | The public storefront, including the local preview | **Online Store → Preferences** (Store access / password) |

When `shopify theme dev` asks for a password, it wants the **storefront** password. You can pass it once with `--store-password` or the `SHOPIFY_FLAG_STORE_PASSWORD` environment variable.

### Installing and signing in
Shopify CLI is a Node package (Node 22.12+ and Git 2.28+ are required). You run these in Terminal, from any folder. See [Running the commands](../README.md#running-the-commands) if you haven't used Terminal much.

First check whether it's already installed:

```bash
shopify version
```

If that prints a version number (this course uses 5.2.1), skip the install. If it says `command not found`, install it:

```bash
npm install -g @shopify/cli@latest
```

Then run `shopify version` again to confirm. (Homebrew works too: `brew tap shopify/shopify`, then `brew install shopify-cli`.)

There's no separate login step for themes. The first theme command you run with `--store` opens a browser to sign in, then the CLI remembers the store. `shopify auth logout` signs you out, and also **deletes your development themes**, so don't use it as a "reset".

### Starting a theme: `theme init`
`shopify theme init` clones a starter theme from Git into a new folder, inside whichever folder Terminal is in. **You don't need to run these:** both themes already exist (see below). This is how they were made.

Skeleton, the default starter (minimal, good for learning):

```bash
shopify theme init course-theme
```

Horizon, Shopify's flagship theme:

```bash
shopify theme init branch-theme --clone-url https://github.com/Shopify/horizon.git --latest
```

**Skeleton** is a teaching theme: a handful of sections, two blocks, three snippets. That's why the exercises use it. **Horizon** is what a real store would start from today: theme blocks everywhere, nested groups, a hundred block files. You already have both: [course-theme/](../course-theme/) (Skeleton 1.0.0) and [branch-theme/](https://github.com/Shopify/horizon/tree/c531fd5bb8904e7f871c308b15c64a7cb0de8e20/) (Horizon 4.5.0).

### The three theme roles
A store holds a library of themes. Each has a **role**:

```
                       shopify theme push --unpublished
  local folder  ─────────────────────────────────────────►  UNPUBLISHED theme
       │                                                     (a draft in the library;
       │ shopify theme dev                                    merchants can preview,
       ▼                                                      customize, publish it)
  DEVELOPMENT theme                                                 │
  (hidden, one per developer/machine,                               │ shopify theme publish
   deleted after 7 days idle or on                                  ▼
   auth logout, not counted in the                            LIVE theme
   theme limit)                                               (what customers see; only one)
```

- **Live** (also called published or main): the one theme customers see.
- **Unpublished**: drafts in the theme library. Safe to push to; nobody sees them unless you share a preview link.
- **Development**: a hidden theme that `theme dev` creates and keeps in sync with your folder. It doesn't count toward the store's theme limit.

`shopify theme list --role live|unpublished|development` filters by role.

### Previewing locally: `theme dev`

In Terminal, go to the folder you cloned this repository into. If it's in your home folder, that's:

```bash
cd ~/shopify-course
```

Then start the preview:

```bash
shopify theme dev --store branch-play-demo.myshopify.com --path course-theme --port 9293
```

The first time, a browser window opens to sign in to Shopify, then Terminal asks for the **storefront** password. When it prints a `http://127.0.0.1:9293` link, open it in your browser. This command keeps running: leave that Terminal window open, and press Ctrl+C there when you're done.

This uploads the folder to your development theme, then serves a local proxy at `http://127.0.0.1:9293` that renders your theme with the store's real products. While it runs:

- Saving a file uploads it. CSS and section changes **hot reload** (the page updates without a refresh); other changes trigger a full refresh. `--live-reload full-page` or `off` changes this.
- The terminal also prints a theme editor link and a shareable preview link for the development theme.
- `--port` picks the local port (default 9292). The course uses 9292 for the Horizon capstone and 9293 for the sandbox.
- **Only run one `theme dev` per store at a time.** Both previews use the same development theme, so the second one overwrites the first. Stop the capstone preview (Ctrl+C) before starting the sandbox.

**`--theme-editor-sync`.** By default, `theme dev` replaces the development theme with your local files every time it starts. If you also customize the development theme in the theme editor, those edits live only on the store. With `--theme-editor-sync`, the CLI pulls editor changes to JSON files back into your folder while it runs. If local and remote JSON disagree at start-up, it asks which to keep; `--reconciliation-strategy keep-local|keep-remote|abort` answers in advance.

### Moving code around: push, pull, publish, share

Run these in Terminal from inside the theme folder (for the sandbox: `cd ~/shopify-course/course-theme`). Each one is a separate command; you won't need them all at once.

Create a **new** unpublished theme called "Course sandbox" from your folder:

```bash
shopify theme push --unpublished --theme "Course sandbox"
```

Update that theme later (by name or by its ID):

```bash
shopify theme push --theme "Course sandbox"
```

Upload only some files, here just the section files, to a theme by ID:

```bash
shopify theme push --theme 123456789 --only "sections/*.liquid"
```

Refuse to push if Theme Check finds errors:

```bash
shopify theme push --theme "Course sandbox" --strict
```

Download the live theme's JSON templates (the files merchants change in the editor):

```bash
shopify theme pull --live --only "templates/*.json"
```

Make the sandbox the live theme (it asks you to confirm):

```bash
shopify theme publish --theme "Course sandbox"
```

Create a throwaway unpublished theme with a random name and get a preview link:

```bash
shopify theme share
```

**Gotcha:** `push` without `--nodelete` deletes remote files that don't exist locally. `push` to the live theme requires `--allow-live` in scripts, for good reason.

### Theme Check
Theme Check is Shopify's linter for Liquid and JSON. It catches syntax errors, unknown filters, missing snippets and templates, unused variables, invalid schemas, missing translation keys, and performance problems such as parser-blocking scripts. The sandbox's [.theme-check.yml](../course-theme/.theme-check.yml) contains one line:

```yaml
extends: theme-check:recommended
```

Run it with `shopify theme check --path course-theme`. It exits non-zero at `--fail-level` (default `error`), which makes it usable in CI. The same checks run inside VS Code through the Shopify Liquid extension, so you see them as you type. `shopify theme check --list` prints all enabled checks.

### Git for themes, and editor drift
A theme is just files, so it goes in Git like any other code. The catch is that **two kinds of people edit it**:

- Developers edit `.liquid`, CSS and JS in the repo.
- Merchants edit **JSON** in the theme editor: `templates/*.json`, `sections/*-group.json` and `config/settings_data.json`. Every "move this section" or "change this heading" rewrites those files on the store.

So after a week of merchandising, the live theme's JSON no longer matches `main`. That's **editor drift**. If a developer then runs `theme push` from a stale repo, it silently wipes the merchant's work.

How teams handle it:

1. **Shopify's GitHub integration.** In the admin, **Online Store → Themes → Add theme → Connect from GitHub**, pick a repo and branch. Sync is two-way: a push to the branch updates the theme, and every save in the theme editor or code editor becomes a commit on the branch (edits a few seconds apart are batched; the commit names the shop and the editor). The common pattern is to connect `main` to the live theme, build features on other branches with `theme dev`, and merge to deploy. Limits: the branch must use the standard theme folder layout (no `src/` + `dist/` build output), editor-to-Git sync can't be turned off, and once disconnected a branch can't be reconnected to the same theme.
2. **Pull before you work.** Without the integration, start every task with `shopify theme pull --live --only "templates/*.json" --only "sections/*.json" --only "config/settings_data.json"`, commit that as "Sync editor changes", then branch.
3. **Treat JSON as merchant-owned on deploys.** Push code with `--ignore "templates/*.json" --ignore "config/settings_data.json"`, or list them in `.shopifyignore`, so a deploy never overwrites content.

### `.shopifyignore`
A file at the theme root listing paths the CLI should skip for `push`, `pull` and `dev`. It accepts plain names, wildcards and regular expressions; the sandbox's [.shopifyignore](../course-theme/.shopifyignore) shows all three. **Gotcha:** it applies in both directions. If you ignore `templates/*.json`, `pull` won't fetch them either, and a brand-new template you create locally won't upload until you push it explicitly with `--only`.

### Environments in `shopify.theme.toml`
Typing `--store … --port …` gets old, and teams with a staging store and a production store need to make sure they use the right one. Put a `shopify.theme.toml` at the theme's root:

```toml
[environments.sandbox]
store = "branch-play-demo"
port = "9293"

[environments.capstone-preview]
store = "branch-play-demo"
theme = "Branch Play preview"
```

Then `shopify theme dev -e sandbox`. Each table can set any flag of the command (with `true` for booleans), except `environment`, `path` and `verbose`, which are ignored. An environment named `default` applies automatically. Command-line flags override environment variables, which override the file. `push`, `pull`, `list`, `check`, `publish`, `share`, `delete`, `info` and `rename` accept several `-e` flags at once, for example to push to two stores.

**Gotcha:** the file can hold a `password` (a Theme Access token used for CI). Don't commit one. Keep secrets in environment variables (`SHOPIFY_CLI_THEME_TOKEN`) and commit only the store and port.

## Read
- [Dev stores](https://shopify.dev/docs/apps/build/dev-dashboard/development-stores): how to create them, the plan options, and the limits (no transfer, no real payments, always password-protected).
- [Shopify CLI for themes](https://shopify.dev/docs/storefronts/themes/tools/cli): development themes, the required folder structure, `.shopifyignore`.
- [theme dev reference](https://shopify.dev/docs/api/shopify-cli/theme/theme-dev): every flag, including `--theme-editor-sync` and `--store-password`.
- [Environments](https://shopify.dev/docs/storefronts/themes/tools/cli/environments): the `shopify.theme.toml` format and flag precedence.
- [Shopify GitHub integration](https://shopify.dev/docs/storefronts/themes/tools/github): two-way sync, what gets committed, conflict behaviour, limits.
- [Version control best practices](https://shopify.dev/docs/storefronts/themes/best-practices/version-control): main-branch-as-live-theme, and how to handle themes with a build step.
- [Theme Check](https://shopify.dev/docs/storefronts/themes/tools/theme-check): what it checks and where it runs.
- [Password page (Help Center)](https://help.shopify.com/en/manual/online-store/themes/password-page): where the storefront password lives (Online Store → Preferences).

## Watch
- [How to use Shopify CLI to develop FASTER (Easy Setup)](https://www.youtube.com/watch?v=zeZTgOiU0LI) — Bosidev | Shopify Developer, Feb 2025, ~7 min. The `theme dev` → edit → `theme push` loop from 02:19. Skip the store-creation part (00:48): it predates the Dev Dashboard.
- [Shopify GitHub Integration Explained (Best Workflow for Developers in 2026)](https://www.youtube.com/watch?v=i368D7hqX-Y) — Coding with Jan - Shopify Developer, Jul 2025, ~10 min. From 04:29: main branch connected to the live theme, feature branches with the CLI, merge to deploy. This is the drift answer in practice.

## Exercises

### Warm-up (15–30 min)
1. Run `shopify version` and `shopify theme list --store branch-play-demo.myshopify.com`. Write down each theme's name, ID and role.
2. In the admin, open **Settings → Plan** and confirm it's a development store on Plus with no trial countdown.
3. Open **Online Store → Preferences** and find the storefront password. Save it in your password manager as "branch-play-demo storefront".
4. Run `shopify theme check --list --path course-theme` and pick three checks whose names you can't explain. Look them up.

**Done when:** you can say, without looking, which theme is live, which password `theme dev` wants, and what each of your three checks catches.

### Build (1–3 h)
1. Stop any running `theme dev` (the capstone preview). Start the sandbox:
   `shopify theme dev --store branch-play-demo.myshopify.com --path course-theme --port 9293` (from `shopify-course/`). Open http://127.0.0.1:9293.
2. In [sections/hello-world.liquid](../course-theme/sections/hello-world.liquid), change the `<h1>` to "Branch Play sandbox". Watch it hot reload. Then change a colour in the `{% stylesheet %}` block and watch that too.
3. Run Theme Check: `shopify theme check --path course-theme`. It should report no offenses. Now break something on purpose: add `{{ product.title | shout }}` to the hello-world section and run it again. Read the error, then remove the line.
4. Stop `theme dev`. Push the folder as a new unpublished theme called **Course sandbox**:
   `shopify theme push --unpublished --theme "Course sandbox" --path course-theme --store branch-play-demo.myshopify.com`
   Run `shopify theme list --role unpublished` and note its ID.
5. Create `course-theme/shopify.theme.toml` with an environment named `sandbox` (store and port). From inside `course-theme/`, run `shopify theme dev -e sandbox` and check that it starts on port 9293 without you typing the store.
6. Commit. The sandbox is part of the course repository, so run these from the `shopify-course` folder (`cd ~/shopify-course`), one at a time: `git add course-theme`, then `git commit -m "Sandbox: hello-world heading, CLI environment"`.

<details><summary>Hint</summary>

- If `theme dev` stops at a password prompt, it's the storefront password from step 3 of the warm-up. Pass `--store-password` or export `SHOPIFY_FLAG_STORE_PASSWORD` in your shell, not in the TOML.
- Running the push twice with `--unpublished` creates two themes. After the first push, use `--theme "Course sandbox"` (or the ID) without `--unpublished`.
- Run `-e` commands from the folder that contains `shopify.theme.toml`. The `path` key is ignored inside an environment.
</details>

**Done when:** `shopify theme list` shows "Course sandbox" as unpublished; the sandbox preview shows "Branch Play sandbox"; `shopify theme check --path course-theme` reports no offenses; `git log --stat -1` (from `shopify-course/`) shows your commit with `course-theme/shopify.theme.toml` in it.

### Stretch (optional)
1. **See drift happen.** Open Course sandbox in the theme editor (Online Store → Themes → Course sandbox → Customize). Add the "Custom section" to the home page and save.
2. Run `shopify theme pull --theme "Course sandbox" --only "templates/index.json" --path course-theme`, then `git diff`. That diff is drift: a change made on the store that your repo didn't know about.
3. Decide what to do with it (commit as "Sync editor changes", or discard) and write one paragraph in PROGRESS.md on which drift strategy you'd recommend for Branch, and why.
4. Optional: give the sandbox its own private GitHub repo (the steps are in [Module 11, Build 1](11-shipping-like-a-team.md#build-1-30-min-the-sandbox-on-github-you-run-these)) and connect it with **Add theme → Connect from GitHub**. Make an editor change and watch the commit appear.

**Done when:** you have a `git diff` that came from the theme editor, and a written recommendation.

## Check yourself

1. A colleague says "I made a dev store from the admin's store switcher". What do you check, and why does it matter?
<details><summary>Answer</summary>Settings → Plan. The switcher's "Create new store" starts a merchant trial that becomes a paid plan; a dev store comes from the Dev Dashboard or `shopify store create dev`, is free, can use the Plus plan, and has no trial countdown. It matters for cost, and because a trial store isn't on Plus, so Plus-only features won't behave as they would for the brand.</details>

2. What are the three theme roles, and which one does `theme dev` use?
<details><summary>Answer</summary>Live (the one customers see), unpublished (drafts in the library), development (hidden, created by `theme dev`, deleted after seven days of inactivity or on `auth logout`, not counted toward the theme limit). `theme dev` uses the development theme.</details>

3. Why can a `theme push` from a clean Git checkout still destroy work?
<details><summary>Answer</summary>Merchants change JSON templates, section groups and `settings_data.json` through the theme editor. If the repo hasn't pulled those changes, pushing overwrites them with stale versions. Fixes: the GitHub integration (editor saves become commits), pulling JSON before each task, or excluding merchant-owned JSON from deploy pushes.</details>

4. What does `--theme-editor-sync` do?
<details><summary>Answer</summary>While `theme dev` runs, it pulls theme editor changes to the development theme's JSON back into your local files, instead of letting the next `theme dev` start overwrite them. `--reconciliation-strategy` decides conflicts non-interactively.</details>

5. Where would you put a Theme Access password for CI, and where not?
<details><summary>Answer</summary>In a CI secret exposed as `SHOPIFY_CLI_THEME_TOKEN` (or passed with `--password`). Not in `shopify.theme.toml` committed to Git, even though the file format allows a `password` key.</details>

6. You ignore `templates/*.json` in `.shopifyignore`. What breaks?
<details><summary>Answer</summary>The ignore works both ways: `pull` won't download them, and a new alternate template you add locally (say `collection.gaming.json`) won't upload with `push` or `dev`. You'd have to push it explicitly with `--only`, or narrow the ignore pattern.</details>

## In the capstone
- Two previews, one store: Horizon on port 9292 (`branch-theme/`), the sandbox on 9293. Only one runs at a time.
- The Branch Play theme ships as an unpublished theme ("Branch Play preview") built with `theme push --unpublished`, never by editing live, so the hiring team can open a preview link.
- `shopify.theme.toml` in `branch-theme/` gets a `capstone-preview` environment, so later deploys can't hit the wrong theme.
- The drift strategy from the stretch becomes the "How we'd run this at Branch" note in the capstone README.

## Proof for your portfolio
- [ ] Commit in `course-theme/` containing `shopify.theme.toml` and the hello-world change.
- [ ] Screenshot of `shopify theme list` showing live, unpublished ("Course sandbox") and development themes.
- [ ] Theme Check output with zero offenses, pasted into PROGRESS.md.
- [ ] PROGRESS.md entry: the dev-store vs trial lesson, and your drift recommendation (one paragraph).
