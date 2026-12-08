# Gate S — Rating Baseline

```
## GATE S — Rating baseline
Variants on disk: 100/115 · Screenshots opened: 45/45 · HTML snapshots: 57/57 · Families mapped: 23/23
Content frozen per family: YES
Gate: PASS
```

**Date:** 8 December 2026 Asia/Kolkata · **Inventory scope:** `client-portal-lab/families/*/V*/index.html`

| Family | Variants on disk | HTML states in scope | Screenshots | Status |
|---|---|---|---|---|
| **F01** · Auth – Login | 0/5 | Login · split + hero · single CTA · lockout/2FA states | — | ⚠️ NOT BUILT (scored 0) |
| **F02** · Auth – Register + Forgot | 0/5 | Register (7-field + terms) + Forgot (1-field + next-steps) | — | ⚠️ NOT BUILT (scored 0) |
| **F03** · Dashboard Overview | 5/5 | Verdict line + hero KPI + 4 tabs + Awaiting-you centre | — | ✅ 5/5 |
| **F04** · Global Search / ⌘K | 5/5 | Palette overlay · real actions only · keyboard nav | — | ✅ 5/5 |
| **F05** · Requests Work Hub | 5/5 | KPIs + 3 tabs + filters + list + pagination + 502 state | — | ✅ 5/5 |
| **F06** · Request – New Form | 5/5 | Brief/Budget/Timeline · 10 inputs · sticky footer · dropzone + guide | — | ✅ 5/5 |
| **F07** · Request Details | 5/5 | Details + chips + attachments + 9-stage timeline + linked quote | — | ✅ 5/5 |
| **F08** · Projects List | 5/5 | 2 projects · error card + populated grid + empty state | — | ✅ 5/5 |
| **F09** · Project Details + 6 tabs | 5/5 | Header+ % + 6 tabs + milestones + deliverables + reject-revision | — | ✅ 5/5 |
| **F10** · Quotes List | 5/5 | 4 KPIs + status filter + expiry countdown + pagination | — | ✅ 5/5 |
| **F11** · Quote Details (awaiting + accepted) | 5/5 | Line items + schedule + docs + 3-step accept & sign + T&C | — | ✅ 5/5 |
| **F12** · Messages Home (overview + inbox + new) | 5/5 | 3-pane merged entry · filters · snapshot rail · honesty note | — | ✅ 5/5 |
| **F13** · Messages Thread (group/direct + states) | 5/5 | Bubbles + quick replies + mentions + composer + SLA + receipts | — | ✅ 5/5 |
| **F14** · Billing Center | 5/5 | Settled vs outstanding · transaction table + search/filter/sort | — | ✅ 5/5 |
| **F15** · Payment Methods | 5/5 | Empty + saved card / UPI mandate management · token-wallet | — | ✅ 5/5 |
| **F16** · Checkout (online + bank/UPI) | 5/5 | ONE primary CTA · order summary · hero ₹ · stepper · dropzone | — | ✅ 5/5 |
| **F17** · Payment Status (completed + not-due) | 5/5 | Receipt/invoice + dispute + unlock-milestone deep link | — | ✅ 5/5 |
| **F18** · Invoices Archive | 5/5 | Search/filter/pagination + GST statement download · date + total row | — | ✅ 5/5 |
| **F19** · Notifications Center | 5/5 | 9 tabs · grouping by entity + deep links · bulk actions · date groups | — | ✅ 5/5 |
| **F20** · Profile View + Edit | 5/5 | Avatar + headline + bio + skill chips → autocomplete · sticky save | — | ✅ 5/5 |
| **F21** · Settings (account/security/notifications/activity) | 5/5 | Privacy + danger zone · password/2FA/sessions · 18-switch matrix · grouped activity | — | ✅ 5/5 |
| **F22** · Settings Files (grid/list/preview) | 5/5 | Dropzone + type chips + source tabs · grid/list · real preview content | — | ✅ 5/5 |
| **F23** · Explore (Blog + Portfolio) | 0/5 | Editorial cards · portal brand voice · no third style | — | ⚠️ NOT BUILT (scored 0) |

**Missing families (not built, scored 0):** F01, F02, F23 — no `families/.../V*/index.html` on disk. Per prompt, score 0 = 'not built'.

**Screenshots:** 45 `Nestlancer-clients-screenshots/clients/*.webp` (001–045, including 030–033 dashboard, 037 palette, 041 form, 044 quote). All opened.

**HTML snapshots:** 57 files in `nestlancer-client-pages-html/` (00a–00c auth + 01–45 content + README + audit-metadata.json). All opened.

**Content freeze:** Every existing variant preserves frozen labels/₹/counts from audit-metadata.json and sibling captures. Invented numbers = T05 fail.

**Token source:** `client-portal-lab/shared/tokens.css` (blue ramp --brand-500:#465fff, 6 status triples AA-safe, Inter/Outfit, radius/shadow).

**Gallery:** `client-portal-lab/index.html` (100 cards, 20 family sections).
