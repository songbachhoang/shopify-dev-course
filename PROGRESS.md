# Learning log

A dated record of what I've built and learned. Each entry links to the evidence: a commit, a screenshot or a preview. Entries are only added for work that's done.

## Summary

| Module | Status | Finished | Evidence |
|---|---|---|---|
| 0 Setup and workflow | In progress | | Dev store, CLI, Horizon preview and an unpublished theme are running |
| 1 How Shopify thinks | In progress | | |
| 2 Liquid fundamentals | Not started | | |
| 3 Theme architecture | Not started | | |
| 4 Core pages from scratch | Not started | | |
| 5 Custom data | Not started | | |
| 6 Collections, navigation, search | Not started | | |
| 7 JavaScript in themes | Not started | | |
| 8 Apps, Functions, checkout | Not started | | |
| 9 Analytics and pixels | Not started | | |
| 10 Performance, SEO, accessibility | Not started | | |
| 11 Shipping like a team | Not started | | |
| 12 Headless | Not started | | |
| Capstone: Branch Play | Started | | Stages 0 and 2 done; see [capstone.md](capstone.md) |

## Entries

### 2026-12-04: Setting up
- Created a free Plus development store, `branch-play-demo`, from the Shopify CLI (`shopify store create dev --plan plus`).
- Learned the difference the hard way: the "Create new store" button in the admin starts a paid merchant trial, while development stores are free and come from the Dev Dashboard or the CLI.
- Installed Shopify CLI 5.2.1. Cloned Horizon 4.5.0 for the capstone and Skeleton for exercises.
- Ran `shopify theme dev` against the store and pushed an unpublished "Branch Play" theme. Learned the three theme roles: live, unpublished, development.
- Theme Check baseline on stock Horizon: 50 warnings, 0 errors.

<!-- Template for new entries:
### YYYY-MM-DD: Module N — short title
- What I built (link to commit or screenshot)
- What I learned that I didn't expect
- What I'd do differently / open question
-->
