# Module 11: Shipping like a team

> **Time:** about 4 hours · **You'll build:** the sandbox theme in a private GitHub repo, with Theme Check on every pull request, a preview theme per branch and a PR template · **Prerequisites:** Modules 0 and 10

## Why this matters

On a brand team the theme has several writers: developers in Git, merchandisers in the theme editor, apps, sometimes an agency. One Canadian furniture retailer runs a GitHub-connected live theme with a page builder app layered on top, so code, editor saves and builder pages all land on the same store. The hard part isn't Liquid. It's making sure nobody's work is silently overwritten, every change is seen on a real preview first, and a bad release can be undone in minutes. This module is that workflow, and its release gate: automated checks against a real preview, not someone clicking around.

## Learning goals

- You can explain which theme files developers own and which ones merchants change, and how the two drift apart.
- You can connect a branch to a theme with Shopify's GitHub integration and say what syncs in each direction.
- You can push a preview theme per branch from the CLI or CI, and share its link.
- You can authenticate the CLI in CI with a Theme Access password, and run Theme Check on every pull request.
- You can plan a publish and rollback, including scheduled launches with Rollouts, and review a theme PR against a checklist.

## Concepts

### Two writers, one theme

A theme is a folder of files, but they don't all belong to the same people:

| Files | Who changes them | How |
|---|---|---|
| `layout/`, `sections/*.liquid`, `blocks/`, `snippets/`, `assets/`, `config/settings_schema.json`, `locales/` | Developers | Git, pull requests |
| `templates/*.json`, `sections/*-group.json`, `config/settings_data.json` | Merchants, through the theme editor (and apps) | Saving in the editor |

The JSON files hold section order, block settings, colours and text. When a merchandiser edits the hero in the **live** theme's editor, the store's `templates/index.json` changes and the repo's doesn't, and the next push of the repo's version wipes the edit. This is **editor drift**, the most common way theme teams hurt each other. Two ways to handle it:

1. **Let Shopify write back to Git.** With the GitHub integration, every save in the editor or code editor becomes a commit on the connected branch.
2. **Pull before you push.** Without the integration, pull the merchant-owned JSON from the live theme into Git regularly, and never push those files blindly.

### The branch model

```
feature/gaming-hero ──PR──▶ main ──(GitHub integration)──▶ live theme
      │                       ▲                                  │
      ▼                       │                                  │
  preview theme          merge after:                editor saves commit
  "pr-42" on the store   Theme Check ✔                back to main as
  (link in the PR)       Lighthouse ✔                 the "shopify" bot
                         review ✔
```

Shopify's version-control guidance recommends this shape: connect `main` to the store and publish from it, so the live theme always matches what's merged. Use other branches for features, and for time-limited campaigns (a sale theme you publish for a week, then switch back).

### Shopify's GitHub integration

Connect a branch from the admin: **Online Store → Themes → Add theme → Connect from GitHub**, then pick the account, repository and branch. A new theme appears in the library, linked to that branch.

What you need to know about it:

- **Two-way sync.** A push to the branch updates the theme. A save in the theme editor, the code editor or by a theme app is committed back to the branch by the `shopify` bot; the commit body names the store and the staff member. Saves within about ten seconds of each other are batched into one commit. Write-back **can't be turned off**.
- **Any connected theme can be published**, and it stays connected when it's live. That's how `main` becomes the live theme.
- **Folder structure.** Only branches with the standard theme folders connect. If your theme has a build step, connect a branch that holds the built output.
- **Conflicts.** The theme editor warns if a save would overwrite newer changes from GitHub; the code editor doesn't, and its version wins. For rare sync failures, the theme's **View logs** shows recent sync events and **Actions → Reset to last commit** pulls the branch again.
- **Disconnecting is final.** You can't reconnect a branch afterwards; connecting again creates a new theme.

**Gotcha:** Shopify commits to `main` while you work, so `git pull` before branching, and expect JSON template conflicts when a merchant and a developer touched the same page. Keep the merchant's settings unless the PR deliberately changes them.

### Preview themes per branch

Every pull request should link to a theme on the real store, with real products. The CLI gives you two kinds:

Both run from the theme folder. In CI, the workflow runs them for you.

A hidden development theme, found again by name on later pushes:

```bash
shopify theme push --development --development-context pr-42 --json
```

A normal unpublished theme in the library (a new one on every run):

```bash
shopify theme push --unpublished --theme "PR 42: gaming hero" --json
```

- **Development themes** are hidden, don't count toward the store's theme limit, and are deleted after seven days of inactivity. `--development-context` (Shopify CLI 5.x) names one per branch or PR and reuses it on the next push, which is exactly what CI needs.
- **Unpublished themes** show in the library and count toward the limit (20 on most plans), so delete them when the PR closes. Use them when a merchant needs to open the preview in the theme editor and leave it there.
- `--json` prints the theme's `previewUrl` (`https://<store>.myshopify.com/?preview_theme_id=<id>`) and `editorUrl`, ready to post on the PR.
- `--strict` refuses to push if Theme Check finds errors.
- On a password-protected store, reviewers need the storefront password before the preview link works.

### CI authentication: Theme Access

CI can't log in through a browser. For theme commands it uses a **Theme Access password**:

1. A store owner or staff member with the Themes permission installs the free **Theme Access** app and creates a password for a named person (for CI, yourself).
2. Shopify emails a link. The password can be viewed **once**, and the link expires after seven days.
3. Store it as a GitHub Actions secret. The CLI reads it from `SHOPIFY_CLI_THEME_TOKEN` (or `--password`), and the store from `SHOPIFY_FLAG_STORE` (or `--store`).
4. Revoke it by deleting the password in the app.

It can only write themes, never read orders or customers: the right credential for a theme pipeline.

**Gotcha:** Shopify's Lighthouse CI action does **not** use Theme Access. It authenticates as an app made in the Dev Dashboard, with `read_products` and `write_themes` scopes, using `client_id` and `client_secret` (older stores may still use a legacy custom-app `access_token`; new custom apps can't be created since January 2026). Plan for two sets of secrets.

**Environments.** Module 0's `shopify.theme.toml` is fine for store names, but never commit a password in it. In CI, use environment variables: flags beat environment variables, which beat the TOML file.

### Publishing and rolling back

A release on a Liquid store is "make a different theme live", so rollback is "make the previous one live again".

- **Before a big launch**, duplicate the live theme (`shopify theme duplicate`, or Duplicate in the admin). The duplicate is your rollback target, with today's settings intact.
- **With the GitHub integration**, rollback is a `git revert` on `main`, and the live theme follows the branch. Practise it before you need it.
- **Single files** can be restored from their older versions in the admin code editor: an emergency tool, not a release process.
- **Scheduled launches: Rollouts.** In the admin under **Markets → Rollouts**, you can schedule a change to the main theme, or a replacement theme, to go live at a set date and time. An **Event** rollout has an end date and reverts on its own, which suits a Black Friday theme. An **Experiment** splits traffic between the current and changed theme and reports results. Rollouts are available from the Basic plan, experiments need Grow or higher, and targeting a single market needs Advanced or Plus. They don't work on vintage themes, and a rollout can't change Liquid templates, so code changes go in a replacement theme.

### Reviewing a theme pull request

The automated checks prove a change builds and pages load. They don't read the logic. A reviewer checks:

- **Preview opened** on desktop and mobile, on the touched pages, with a product that has variants.
- **Merchant settings preserved:** no changes to `settings_data.json` or JSON templates unless that's the point.
- **Editor-safe:** new settings have defaults and translated labels; the section survives a removed block or a blank field.
- **Renames:** every reference to a moved section, snippet, block or setting ID is updated. A template pointing at a deleted section breaks a page.
- **Performance:** no new render-blocking script or third-party host; images through `image_tag` with `sizes`.
- **Accessibility:** new controls keyboard-usable, labelled, announced.
- **Rollback plan** for anything risky.

### The release gate

A gate only works if it runs on its own. Wire these into every pull request, so a broken change can't merge:

1. **Theme Check** on the diff (fast, no store needed).
2. **Preview push** to a development theme on the real store, link posted on the PR.
3. **Lighthouse CI** against the pushed theme, with minimum scores for performance and accessibility.
4. **A smoke check** that fetches the key pages of the preview and fails on errors.

Branch protection on `main` then requires those checks plus one approving review. A person still looks at the preview, but isn't the gate.

## Read

- [Shopify GitHub integration for themes](https://shopify.dev/docs/storefronts/themes/tools/github) — connecting branches, two-way sync, conflicts and logs.
- [Version control for Shopify themes](https://shopify.dev/docs/storefronts/themes/best-practices/version-control) — branch strategies, and how to handle themes with a build step.
- [Continuous integration with Shopify CLI](https://shopify.dev/docs/storefronts/themes/tools/cli/ci-cd) — the environment variables CI needs and an example workflow.
- [Theme Access](https://shopify.dev/docs/storefronts/themes/tools/theme-access) — who can create passwords, and how they expire and are revoked.
- [theme push reference](https://shopify.dev/docs/api/shopify-cli/theme/theme-push) — every flag, including `--development-context`, `--strict` and `--json`.
- [Lighthouse CI for themes](https://shopify.dev/docs/storefronts/themes/tools/lighthouse-ci) and the [action's README](https://github.com/Shopify/lighthouse-ci-action) — what it tests and how it authenticates.
- [shopify/theme-check-action](https://github.com/Shopify/theme-check-action) — the official Theme Check action, with diff-only annotations.
- [Schedule and test storefront changes with Rollouts](https://changelog.shopify.com/posts/schedule-and-test-storefront-changes-with-rollouts) — the March 2026 announcement.

## Watch

- [Shopify GitHub Integration Explained (Best Workflow for Developers in 2026)](https://www.youtube.com/watch?v=i368D7hqX-Y) — Coding with Jan - Shopify Developer, Jul 2025, ~10 min. Git concepts mapped onto Shopify: the live theme on `main` through the integration, feature branches as preview themes. Watch how he handles editor commits coming back.

## Exercises

All of this runs against the sandbox. Don't connect the capstone theme or push to the live theme.

### Warm-up (20 min): see the drift happen

1. Start the sandbox preview, open the theme editor for the development theme, and change one setting on the home page. Save.
2. In another terminal, run `git status` in `course-theme/`. Nothing changed locally. Now run `shopify theme pull --development --only "templates/*.json" --path course-theme` and run `git diff`.
3. Revert it: `git checkout -- templates/`.

**Done when:** you've seen your editor change appear in `git diff` only after a pull, and you can say in one sentence why that's dangerous on a live theme.

<details><summary>Hint</summary>

`theme dev --theme-editor-sync` pulls editor changes into your local files while it runs; `--reconciliation-strategy keep-local|keep-remote|abort` settles conflicts at startup.

</details>

### Build 1 (30 min): the sandbox on GitHub (you run these)

The sandbox lives inside this course's repository, but Shopify's GitHub connection expects the theme at the top of its own repository. So you copy it out once and give the copy its own repo. In Terminal, one command at a time (the paths assume the course is cloned into your home folder):

1. Copy the sandbox theme into its own folder:
   ```bash
   cp -R ~/shopify-course/course-theme ~/course-theme
   ```
   Move into the copy. Every command for the rest of this module runs from here:
   ```bash
   cd ~/course-theme
   ```
   Start a Git repository on a `main` branch:
   ```bash
   git init -b main
   ```
   Stage every file:
   ```bash
   git add -A
   ```
   Make the first commit:
   ```bash
   git commit -m "Sandbox theme"
   ```
   Create a private GitHub repository and push to it. This needs the GitHub CLI, signed in once with `gh auth login`:
   ```bash
   gh repo create course-theme --private --source . --remote origin --push
   ```
2. Check that `.gitignore` covers `.shopify/` and any `.env` file, and that no `shopify.theme.toml` in the history contains a `password` line.
3. Optional: connect `main` from the admin (Online Store → Themes → Add theme → Connect from GitHub). Leave it unpublished.

**Done when:** `gh repo view course-theme` shows a private repository, and its files start with `layout/`, `sections/` and the other theme folders at the top level.

### Build 2 (1 h): Theme Check on every pull request

1. Add `.github/workflows/theme-check.yml` that runs on `pull_request` and uses `shopify/theme-check-action@v2` with `theme_root: .` (the theme is at the top of this repo) and `token: ${{ github.token }}`.
2. Push it on a branch, open a PR, and watch it pass.
3. On another branch, break something on purpose (a `{% if %}` with no `{% endif %}`) and open a PR. The check should fail with an annotation on the line.
4. In GitHub → Settings → Branches, protect `main`: require the Theme Check status and a pull request before merging.

**Done when:** a PR with a Liquid error shows a red check and can't be merged, and a clean PR shows green.

<details><summary>Hint</summary>

The README's example uses `on: [push]`; change it to `pull_request`. The `base: main` input limits annotations to files changed in the PR. If you prefer the plain CLI: set up Node 22, `npm install -g @shopify/cli`, then `shopify theme check --fail-level error`. Branch protection on private repos may need a paid GitHub plan; if it isn't available, say so in `PROGRESS.md` and rely on the red check.

</details>

### Build 3 (1 h): a preview theme per branch

1. Locally first, from `~/course-theme`: `shopify theme push --development --development-context "$(git branch --show-current)" --json`. Open the `previewUrl`. Push again and check that the same theme ID is reused.
2. Install the Theme Access app on the dev store and create a password for yourself. Save it as the repo secret `SHOPIFY_CLI_THEME_TOKEN`, and `branch-play-demo.myshopify.com` as `SHOPIFY_FLAG_STORE`.
3. Add `.github/workflows/preview.yml`: on `pull_request`, install the CLI, run the push with `--development-context "pr-${{ github.event.number }}" --strict --json`, and post the preview link as a PR comment.
4. Open a PR and click the link.

**Done when:** every PR gets a comment with a working preview link, and pushing more commits updates the same preview theme.

<details><summary>Hint</summary>

Set `SHOPIFY_FLAG_NO_INPUT: 1` so a missing secret fails fast instead of waiting for a login. Redirect the command's output to a file and read the URL with `jq -r '.theme.previewUrl'`. Post it with `gh pr comment ${{ github.event.number }} --body "..."`, with `GH_TOKEN: ${{ github.token }}` and `permissions: pull-requests: write` on the job.

</details>

<details><summary>Hint: the push fails with a permissions error</summary>

If a development theme can't be created with the Theme Access password, switch to `--unpublished --theme "pr-${{ github.event.number }}"` for the first push and `--theme "pr-…"` afterwards, and add a step that deletes the theme when the PR closes (`shopify theme delete --theme <id> --force`). Unpublished themes count toward the theme limit.

</details>

### Build 4 (20 min): a PR template

1. Add `.github/pull_request_template.md`: what changed and why, preview link, pages to check, desktop and mobile screenshots, this module's review checklist as tick boxes, rollback notes.
2. Open a PR and check it fills in.

**Done when:** new PRs open with your template.

### Stretch (optional): Lighthouse CI on pull requests

1. In the Dev Dashboard, create an app with `read_products` and `write_themes`, install it on the dev store, and save `SHOP_CLIENT_ID`, `SHOP_CLIENT_SECRET`, `SHOP_STORE` and `SHOP_PASSWORD` (the storefront password) as secrets.
2. Add `shopify/lighthouse-ci-action@v1` on `pull_request`, with `product_handle` and `collection_handle` set to real gaming items and `lhci_min_score_accessibility: 0.9`.
3. Open a PR that adds a deliberately huge, eager image to the home page and watch the score drop.

**Done when:** Lighthouse results appear on the PR run, and the bad PR fails its threshold.

<details><summary>Hint</summary>

Without the `password` input, Lighthouse is redirected to the password page and measures that instead. For pass/fail status checks on the PR itself, the action also needs `lhci_github_app_token` (from the Lighthouse CI GitHub app) or `lhci_github_token`.

</details>

## Check yourself

<details><summary>1. A merchandiser changed the homepage in the editor yesterday. Today you merge a PR and their change is gone. What happened, and how do you stop it happening again?</summary>

Answer: The PR carried an old `templates/index.json` and the deploy overwrote the store's newer one. Restore their version from the file history or the bot's commit. Prevent it with the GitHub integration, so editor saves become commits and conflicts surface in Git, or by pulling merchant-owned JSON from the live theme before every release and ignoring those files on code deploys.

</details>

<details><summary>2. What does Shopify's GitHub integration sync, and in which direction?</summary>

Answer: Both directions. Pushes to the connected branch update the theme; saves in the theme editor, code editor or by theme apps are committed back by the `shopify` bot, with the staff member named in the commit. Write-back can't be turned off, and a published connected theme stays connected.

</details>

<details><summary>3. How do you give every pull request its own preview?</summary>

Answer: In CI, push the branch with `shopify theme push --development --development-context pr-<number> --json`, authenticated with a Theme Access password, and post the `previewUrl` on the PR. Development themes are hidden, don't count toward the theme limit and expire after seven days of inactivity.

</details>

<details><summary>4. A release breaks the add-to-cart button at 2 p.m. on a Friday. What's your rollback?</summary>

Answer: Republish the previous theme (the duplicate made before release, or the last known-good one in the library), or `git revert` the merge on `main` if the live theme is connected. Confirm add-to-cart on the live site, then tell the team what was rolled back. Fix forward on a branch with a preview, not on the live theme.

</details>

<details><summary>5. How would you launch a Black Friday theme at midnight and remove it automatically?</summary>

Answer: Prepare the campaign theme as an unpublished theme, then create an Event rollout under Markets → Rollouts that replaces the main theme at the start time and reverts at the end date. If Rollouts didn't fit, I'd publish manually with a duplicate ready to switch back to.

</details>

## In the capstone

- **[Capstone](../capstone.md#stage-2-start-the-theme) Stage 2** pushed an unpublished "Branch Play" theme; repeat that with `--development-context` so each capstone branch gets its own preview.
- Put `branch-theme/` behind the same Theme Check workflow. Its baseline has warnings, so start with `--fail-level error` and ratchet down.
- Before **Stage 10 (Demo-ready)**, duplicate the theme you're about to publish and write the rollback step into the demo notes.
- Use the Lighthouse CI stretch on the gaming collection and a gaming chair, so Stage 8's numbers are checked on every change, not measured once.

## Proof for your portfolio

- [ ] Private GitHub repo for the sandbox, with module work as dated commits and PRs.
- [ ] A PR showing a red Theme Check, then green after the fix.
- [ ] A PR with the bot comment linking to its preview theme.
- [ ] `.github/pull_request_template.md` with the review checklist.
- [ ] `PROGRESS.md`: one paragraph on how you'd handle editor drift on a store where marketing edits the live theme every week.
