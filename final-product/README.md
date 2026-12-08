# Nestlancer Client Portal — client review build

A self-contained preview of the Nestlancer client portal: **20 screens** across overview, requests & projects, quotes & messages, billing & payments, and account & settings.

Each file is the **winning variant** of its page family, chosen by the 50-method rating study (`report.html` · `client-portal-lab/ratings/CONSENSUS.json`), and is copied here with the same naming convention as the admin `final-product/`: `F##-slug__VN.html`.

Open `index.html` from the static server to enter the unified workspace. The shared sidebar, header and footer stay in place while you navigate the selected screens. Each original page remains available as a standalone HTML file.

## Run it

The pages are standalone HTML files with all CSS, JS and assets inlined. Use a static server for the unified workspace: its embedded pages and navigation rely on same-origin browser access.

```bash
cd final-product
python3 -m http.server 8000
# then open http://localhost:8000/
```

No build step, package install or backend is required.

## Pages

| Code | Page | Winning variant | File |
|---|---|---|---|
| F03 | Dashboard Overview | V2 · Verdict Hero | `F03-dashboard-overview__V2.html` |
| F04 | Global Search / ⌘K | V2 · Grouped-by-Entity | `F04-global-search-command-palette__V2.html` |
| F05 | Requests Work Hub | V3 · Attention Queue | `F05-requests-work-hub__V3.html` |
| F06 | Request – New Form | V1 · Classic Brief | `F06-request-new-form__V1.html` |
| F07 | Request Details | V3 · Stepper Process | `F07-request-details__V3.html` |
| F08 | Projects List | V3 · Next-Step Hero | `F08-projects-list__V3.html` |
| F09 | Project Details + 6 tabs | V3 · Your Moves | `F09-project-details__V3.html` |
| F10 | Quotes List | V1 · Unified Quote Triage & Split Inspector | `F10-quotes-list__V1.html` |
| F11 | Quote Details (awaiting + accepted) | V1 · Proposal Workbench & Sticky Acceptance Rail | `F11-quote-details__V1.html` |
| F12 | Messages Home (overview + inbox + new) | V1 · Unified Enriched 3-Pane Workspace | `F12-messages-home__V1.html` |
| F13 | Messages Thread (group/direct + states) | V1 · 3-Pane Collaborative Thread Workbench | `F13-messages-thread__V1.html` |
| F14 | Billing Center | V1 · Settled & Outstanding Ledger | `F14-billing-center__V1.html` |
| F15 | Payment Methods | V1 · Token Wallet Ledger | `F15-payment-methods__V1.html` |
| F16 | Checkout (online + bank/UPI) | V3 · Bento Cash Desk | `F16-checkout__V3.html` |
| F17 | Payment Status (completed + not-due) | V2 · Milestone Timeline | `F17-payment-status__V2.html` |
| F18 | Invoices Archive | V4 · Awaiting-You Workbench | `F18-invoices-archive__V4.html` |
| F19 | Notifications Center | V3 · Split Triage Reader & Queue | `F19-notifications-center__V3.html` |
| F20 | Profile View + Edit | V2 · Live Split Editor & Preview | `F20-profile-view-edit__V2.html` |
| F21 | Settings (account/security/notifications/activity) | V2 · Sticky Left-Rail Control Center | `F21-settings__V2.html` |
| F22 | Settings Files (grid/list/preview) | V3 · Split Drive & Live Preview | `F22-settings-files__V3.html` |

## Not yet shipped

Three families were never built in the lab and therefore have no winner: **F01 Auth – Login**, **F02 Auth – Register + Forgot**, **F23 Explore** (15 variants, all scored 0). When they land, run `python3 build-final-product.py` from the repo root to add their winners here.

## How the copies were made

The lab variants live at `client-portal-lab/families/F##-*/VN/index.html` and share CSS, icons and behaviour files. Each copy here is made standalone, following the admin `final-product/` conventions:

- `shared/tokens.css`, `shared/base.css`, `shared/workspace-layout.css` and `assets/lab-core.css` / `lab-core.js` are inlined into the page.
- The favicon and full logos are embedded as data URIs; the `lab-icons.svg` sprite is inlined with collision-proof ids.
- Lab-relative navigation is rewritten to the flat names: cross-page links open the **target family's winner file** (query strings such as `?quote=` / `?thread=` are preserved), variant-hop links (prev/next variants) resolve to this family's shipped winner, and lab-gallery links open this workspace `index.html`.
- Like the admin build, pages accept `?workspace=1` (added automatically by the workspace shell) to hide lab chrome and the page's own sidebar while embedded.

## Data note

This is a **historical snapshot** captured in October 2026. Figures and records are not live. Actions in the preview change local state only — no production connection is made and no server action is performed.

## Screenshots

Full-page screenshots of every page (1440px wide) are in `screenshots/`. `screenshots/_screenshot-log.json` records each capture.

## Verification

All 21 HTML files (20 pages + the workspace shell) were loaded in headless Chromium from a static server:

- 21/21 rendered with no console errors and no failed requests
- no horizontal overflow at 1440px
- design tokens resolve on every page; real text content renders
- all CSS/JS/assets inlined — no external dependencies

See `_internal/_playwright-check.json` for the per-page record. This is a render-level check only — no axe or Lighthouse audit was run.

## Notes

- `_internal/` holds internal build records (`WINNERS.json`, `_playwright-check.json`). They are not needed to run the preview.
- `build-final-product.py` (repo root) regenerates the copies, `index.html`, and `WINNERS.json` from the lab + rating data; `verify-final-product.py` re-runs the browser checks and screenshots.
- The preview uses a historical data snapshot; it is not a production system.
