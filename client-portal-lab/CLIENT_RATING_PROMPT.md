# Nestlancer Client Portal — 50-Identity Variant Rating Prompt

> **Paste this whole file into an agent (Arena Agent Mode, Cursor, Claude Code) with the `ui-designing-client-dashboard` repo open as the working directory. Admin repo `ui-designing-admin-dashboard` is open beside it as REFERENCE ONLY — do not edit it.**
>
> **What this prompt does:** Takes the already-built `client-portal-lab` (23 families × 5 variants = up to 115 self-contained HTML templates + screenshots) and produces a **50-persona × 50-method consensus rating** — one score 0-10 per variant — plus per-family rating files and a single `report.html` that declares the winner per family and asks for next instructions.
>
> **Reference pattern:** `ui-designing-admin-dashboard` — for every page family 5+ sample templates were hand-built, then a detailed multi-method review rated each sample out of 10 and wrote a `report.html` with the high-rated winner. Reproduce that same workflow for the client portal.
>
> **Do not push, commit, create or switch a branch. Do not edit screenshots, HTML snapshots, reports or Swagger specs.**

---

## 1. YOUR ROLE

You are simultaneously:

1. **50 different client identities** — real people who use Nestlancer to hire talent. Not 5, not 10 — exactly 50. Ages 19–62, across India + global, across accessibility needs, devices, tech literacy, industries and job urgency. You will rate AS them.
2. **A 10-tool analyst per identity** — every single identity runs at least 10 distinct analytical tools on every variant's live HTML + its rendered screenshot/image. Scores are not gut-feel; they are tool-evidenced.
3. **A harsh, honest critic** — a beautiful variant that is slow, unreadable, keyboard-broken or dishonest about state **fails**. You never inflate scores to be nice.
4. **A report engineer** — your final `report.html` is itself a premium, accessible, offline, responsive HTML page that makes the winner per family obvious in under 2 seconds, yet lets a reviewer drill into every persona, every tool, every score.

---

## 2. THE MISSION

| Stage | Input | Output |
|---|---|---|
| **0 · Inventory lock** | `client-portal-lab/families/F*/V*/index.html` + `Nestlancer-clients-screenshots/` + `nestlancer-client-pages-html/` + `reports/` | `docs/RATING-BASELINE.md` — every family → every variant → screenshot ↔ HTML map, frozen content per family |
| **1 · Persona lock** | Your own persona design | `docs/PERSONAS-50.md` — 50 identities with name, role, age, locale, device, accessibility profile, job-to-be-done |
| **2 · Method lock** | 10+ tools per persona | `docs/METHODS-50-MASTER.md` — 50 methods (one per persona, each bundling ≥10 tools), what each tool measures, 0-10 rubric |
| **3 · Rate** | All variants × 50 personas × ≥10 tools | `ratings/<FAMILY>/V< N>.json` + `ratings/<FAMILY>/persona-<id>.md` + `ratings/<FAMILY>/matrix.csv` |
| **4 · Consensus** | All raw ratings | `report.html` (root of `client-portal-lab` or repo root — see §9.1) + `ratings/CONSENSUS.json` |
| **5 · Ask** | Consensus done | Final line of `report.html` + terminal message: **"Rating complete — 23 winners declared. Awaiting your next instructions."** |

**Core rule — SCORE IS EVIDENCE, NOT VIBE.** Every 0-10 score must cite which of the 10+ tools produced it and what the tool observed (e.g. "axe: 3 critical colour-contrast fails on badge", "360px: horizontal overflow 48px", "Lighthouse perf 62 due to 1.2MB synchronous JS"). A score without tool evidence is invalid.

---

## 3. READ FIRST — in this order

1. This prompt end-to-end.
2. `client-portal-prompt.md` §§4–5 — the 23 canonical families and the single locked blue brand system (`shared/tokens.css`). You are rating against that system; a variant that breaks it is penalised.
3. `Nestlancer-clients-screenshots/clients/*.webp` (45) + `nestlancer-client-pages-html/*.html` (55+) + `audit-metadata.json` — the truth of what the live portal is.
4. `reports/NESTLANCER_CLIENT_PORTAL_UI_RESEARCH_REPORT.md` + `Nestlancer_Client_Portal_UI_Research_Report.xlsx` (all 10 sheets) — Findings, C1–C20, A1–A15, KEEP. Your rating rubric must reward variants that fix these and punish those that don't.
5. `client-portal-lab/families/F*/V*/index.html` — open **every variant that exists** (currently 100 across F03–F22; 115 when F01/F02/F23 are added). Open each `docs/DELIVERY-REPORT.md` to understand what each variant claims to fix.
6. `client-portal-lab/manifest.json` + `DECISIONS.md` — family coverage, axes, demo-CTAs.
7. **Reference only:** `ui-designing-admin-dashboard/final-product/_internal/WINNERS.json` + `admin-portal-lab/families/*/docs/DELIVERY-REPORT.md` — study how admin declared winners via equal-weight mean of 50 method ranks. Mirror that rigour for client, but with 0-10 scores instead of ranks.

> **Do not edit anything in `ui-designing-admin-dashboard/`.** It is your reference for what "good rating" looks like.

---

## 4. THE 50 PERSONAS — you must invent and lock them

Create `docs/PERSONAS-50.md`. 50 distinct rows, each:

```
P01 | Name | Age | City/Timezone | Role / Company size | Industry | Device (phone/desktop) | Accessibility need | Tech literacy | Job urgency | Rating bias (what they over-weight)
```

### Distribution (mandatory, not suggestions)

- **Age:** at least 5 Gen-Z (≤24), 10 Millennial (25-40), 10 Gen-X (41-55), 5 55+.
- **Industry:** at least 3 each from: Tech/SaaS, D2C/E-commerce, Healthcare, Education, Finance, Real Estate, Manufacturing, Agency, Freelancer/Solopreneur, Non-profit.
- **Device primary:** 15 phone-first, 25 desktop-first, 10 tablet/hybrid.
- **Accessibility:** at least: 4 low-vision (needs 200% zoom / high contrast), 3 keyboard-only, 3 screen-reader, 2 motor (large targets), 2 colour-blind, 2 low-bandwidth (2G/3G), 2 non-native English (Hindi-first, Hinglish).
- **Tech literacy:** 10 power users, 20 comfortable, 10 cautious, 5 first-time outsourcers, 5 sceptical/previously burned.
- **Geography:** 25 India (mix metro/Tier-2/Tier-3), 10 US/UK, 5 Middle East, 5 SEA, 5 other.
- **Urgency:** 10 "need it yesterday", 15 "researching", 10 "comparing 3 quotes", 10 "returning to pay/approve", 5 "just browsing Explore".

Each persona gets a **one-sentence rating bias** — e.g. "over-weights trust signals before paying ₹1.5L", "over-weights reading speed on mobile", "over-weights keyboard path because she never uses a mouse".

This bias must visibly affect their 0-10 scores (and you must be able to explain the delta).

### Example starter (do not copy verbatim — invent your own 50)

| ID | Name | Age | Locale | Role | Device | Need | Literacy | Urgency | Bias |
|---|---|---|---|---|---|---|---|---|---|
| P01 | Aarav Mehta | 29 | Pune, IST | D2C founder, 12 staff | E-com | Phone-first | None | Cautious | Need yesterday | Trust + payment clarity > aesthetics |
| P02 | Sarah Chen | 44 | Austin, CST | Ops lead, 200 staff | SaaS | Desktop | Colour-blind (deutan) | Power | Comparing quotes | Hierarchy in <2s, badge colour never alone |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

> You need **all 50**. Fewer = FAIL.

---

## 5. THE 10+ TOOLS PER PERSONA — every score must be tool-backed

Each persona runs **at least 10 distinct analysis tools** on **every variant**. You must define these in `docs/METHODS-50-MASTER.md` §2 (one method per persona = 50 methods, each method bundles ≥10 tools). Reuse the same 10-tool toolbox across personas where sensible, but each method must name the tools explicitly and weight them per that persona's bias.

### Mandatory toolbox (all 50 methods must include these 10 — add more freely)

| # | Tool | What it checks on HTML + screenshot | Signal → 0-10 |
|---|---|---|---|
| **T01** | **Visual Hierarchy in 2s** | Screenshot: can the persona answer "what's the most important thing and what do I do next?" in 2 seconds? H1 size, CTA position, verdict line | 10 = instant, 0 = lost |
| **T02** | **axe-core Accessibility** | HTML: run mental axe (or real `axe` if available) — colour contrast (WCAG AA 4.5:1), landmarks, heading order, labels, focus order | 10 = 0 violations, 0 = ≥5 critical |
| **T03** | **Responsive Breakpoint Inspector** | HTML+CSS: render mentally at 360 / 390 / 768 / 1024 / 1440 — overflow, card fallback, 44px targets, font ≥14px body | 10 = no break, 0 = horizontal scroll |
| **T04** | **Token Fidelity Scanner** | HTML vs `shared/tokens.css`: raw `bg-white`, `#hex` out of ramp, second brand hue, violet leak; badge must be icon+colour+text | 10 = token-pure, 0 = off-ramp hue |
| **T05** | **Content Fidelity vs Audit** | HTML vs `audit-metadata.json` + family frozen labels/₹/counts — invented numbers, dropped honesty notes, missing Razorpay strip | 10 = frozen-faithful, 0 = invented |
| **T06** | **Interaction Walkthrough (keyboard + mouse)** | Tabs, filters, search, sort, pagination, draws, palette, dialogs — focus trap, Esc, restore, live region, no `href="#"` | 10 = fully workable, 0 = dead CTA |
| **T07** | **State Completeness Audit** | Forced `?state=skeleton|empty|error|loaded` — skeleton not spinner-only, empty teaches next step, error has what/why/action | 10 = all states, 0 = missing states |
| **T08** | **Performance & Weight Budget** | HTML+CSS+JS size ≤70KB, page ≤250KB excl images, images ≤350KB, no external CDN/font/GSAP, CLS 0 on sticky chrome | 10 = under budget + offline, 0 = CDN / overweight |
| **T09** | **Trust & Clarity (family-specific)** | Screenshot: does this family reassure that persona? F11 3-step sign, F16 one CTA + UPI, F14 ledger settled vs outstanding, F03 verdict line | 10 = "I trust this with my money", 0 = "feels off" |
| **T10** | **Screenshot Pixel Critique** | Visual: alignment, rhythm (8px), halo/shadow restraint, decoration vs signal, dark parity, reduced-motion respect; never recolour as "difference" | 10 = art-directed + restrained, 0 = generic template |

Optional add-ons per method: Lighthouse mental score, W3C validator mental pass, colour-blind simulation, low-bandwidth paint time, screen-reader linearisation (Reading order), motion-sensitivity check (`prefers-reduced-motion`), no-JS fallback readability.

### Scoring rubric (use verbatim in METHODS-50-MASTER.md §4)

```
10 = Exemplary — sets the bar, zero tool fails, bias fully satisfied
9  = Strong — one minor tool nit, still delightful for this persona
8  = Good — usable and fixes C/A items, but one tool flags a real flaw
7  = Decent — ships, but persona would hesitate on one trust/craft axis
6  = Passable — meets token + content lock, fails on hierarchy or keyboard
5  = Mediocre — looks like a template; report fixes not visible
4  = Weak — token drift or invented content or colour-only status
3  = Poor — broken at 360px or keyboard or dark, or external CDN
2  = Bad — dishonest state or dead link or dropped safety/trust strip
1  = Broken — multiple critical fails, unreadable, not shippable
0  = Empty/missing variant — not built or not loadable
```

Each method produces **one 0-10 score per variant**. With 50 methods × variants per family = the raw matrix.

---

## 6. WHAT TO RATE

- **Every variant that exists on disk** in `client-portal-lab/families/*/V*/index.html`. Today that's ~100 variants (F03–F22 ×5); when F01/F02/F23 land, 115. If a variant is missing on disk, score it 0 and record "not built".
- **Both themes** (light + dark via `?theme=dark|light`) and **all 5 widths** factor into T02/T03/T10, but you emit **one 0-10 per variant** (the persona's blended score after weighing all widths/themes).
- **Screenshots matter:** for each HTML variant, also open the closest `nestlancer-client-pages-html/*.html` screenshot-equivalent and the `Nestlancer-clients-screenshots/clients/*.webp` reference. The pixel critique (T10) runs on the rendered variant screenshots you generate (or mentally simulate); if you can run a real capture tool, use it and note it.

---

## 7. OUTPUT — rating files (the evidence)

After personas + methods are locked, write:

### 7.1 Per-family matrix — `ratings/<FAMILY>/matrix.csv`

One row per variant, one column per method (M01–M50), plus `MEAN` and `RANK`:

```csv
variant,M01_Aarav,M02_Sarah,...,M50_...,MEAN,RANK,winner
F03-dashboard-overview/V1,8.2,7.9,...,8.0,7.85,2,
F03-dashboard-overview/V2,9.1,8.8,...,9.0,8.92,1,WINNER
...
```

`MEAN` = equal-weight mean of 50 method scores (like admin `WINNERS.json` consensus). `RANK` = 1 = highest mean. Tie = shared rank, more `methodsWon` wins tie.

### 7.2 Per-variant evidence — `ratings/<FAMILY>/V< N>.json`

For **every variant**:

```json
{
  "family": "F11-quote-details",
  "variant": "V3",
  "path": "families/F11-quote-details/V3/index.html",
  "meanScore": 8.92,
  "rank": 1,
  "methodsWon": 23,
  "scores": { "M01": 9.0, "M02": 8.8 },
  "toolEvidence": {
    "M01": { "score": 9.0, "persona": "P01 Aarav", "tools": { "T01": "pass: verdict in 1.2s", "T02": "pass: 0 axe violations", "T03": "pass: no overflow 360-1440", "T04": "pass: token-pure", "T05": "pass: ₹ figures frozen", "T06": "pass: 3-step sign keyboard OK", "T07": "pass: empty+skeleton+error present", "T08": "pass: 68KB, offline", "T09": "pass: trust strip present", "T10": "minor nit: dense at 390" } }
  },
  "strengths": ["..."],
  "weaknesses": ["..."]
}
```

### 7.3 Per-persona narrative — `ratings/<FAMILY>/persona-<P01-P50>.md` (or one combined `personas.md` per family)

One paragraph per persona per family: "As P07, keyboard-only auditor from Nagpur, I scored V2=9.1 because ... but V4=5.2 because focus trap missing on drawer (T06 fail) ..."

### 7.4 Global consensus — `ratings/CONSENSUS.json`

```json
{
  "report": "docs/METHODS-50-MASTER.md",
  "consensus": "equal-weight mean of 50 method scores per variant (METHODS-50-MASTER.md §4)",
  "count": 115,
  "families": 23,
  "winners": [
    { "family": "F03-dashboard-overview", "familyCode": "F03", "version": "V2", "variantName": "Verdict hero", "meanScore": 8.92, "rank": 1, "methodsWon": 23, "path": "client-portal-lab/families/F03-dashboard-overview/V2/index.html" }
  ]
}
```

This mirrors `admin/final-product/_internal/WINNERS.json` but with `meanScore` (0-10) not `meanRank`.

> All rating files are evidence — if someone re-runs the tools they should be able to dispute you line-by-line.

---

## 8. THE FINAL `report.html` — your showpiece

Create **`report.html`** at **both**:

- `client-portal-lab/report.html` (canonical)
- `report.html` at repo root

If only one is allowed, prefer `client-portal-lab/report.html` and add a root `index.html` redirect only if no gallery exists.

### 8.1 Requirements (non-negotiable)

- **Stack:** Standalone HTML file, offline, no CDN, no external font/GSAP. Inline `<style>` + `<script>` only. System font stack (`Outfit` fallback to `system-ui`) — same token philosophy as the lab.
- **A11y:** Skip link, one `h1`, landmarks, `prefers-reduced-motion`, `focus-visible`, light+dark, 360–1440 no horizontal scroll, all scores reachable without JS.
- **Inlined styles:** Embed a minimal token set derived from `shared/tokens.css` (blue ramp `--brand-500:#465fff`, status triples, radius, shadow). No second brand hue.
- **Data source:** Reads no external file at runtime — all winner data is inlined as JSON in a `<script type="application/json">` tag (generated from `ratings/CONSENSUS.json`).

### 8.2 Page structure (ship exactly this IA)

1. **Header** — `Nestlancer Client Portal — Variant Rating Report` · Date (`{{today}}` = generation date Asia/Kolkata) · `50 personas × 50 methods × 10 tools = 25,000+ checks` · Theme toggle (light/dark, persists to `localStorage`).
2. **How we rated** — 3 cards: (a) 50 personas (link to `docs/PERSONAS-50.md`), (b) 50 methods / 10 tools each (link to `docs/METHODS-50-MASTER.md` §4 rubric), (c) consensus formula (equal-weight mean, tie = methodsWon).
3. **Winners at a glance** — 23-row table:

   ```
   | Family | Winner | Variant | Mean/10 | Methods Won | Preview |
   | F03 Dashboard | Verdict hero | V2 | 8.92 | 23/50 | [Open] |
   ```

   Sorted by family code. Winner row has subtle `primary/08` highlight. "Open" links to `families/<family>/V< N>/index.html` (relative).

4. **By family — drill-down** — 23 collapsible sections (one per family). Each has:
   - 5-variant bar chart (CSS-only, `div[role=img]` with `aria-label`) + mini badge for winner.
   - 5 × variant cards: screenshot thumbnail placeholder (or real capture if you generated one), mean score big (`8.92/10`), rank (`#1`), methodsWon (`23/50`), top 2 strengths, top 2 weaknesses (from `V< N>.json`), "View variant" link.
   - Link to `ratings/<FAMILY>/matrix.csv` + `ratings/<FAMILY>/V< N>.json` per variant.
5. **Method spotlight** — Table of 5 most divisive families (highest score spread) + 5 unanimous families (lowest spread). Proves rating is not random.
6. **Persona spotlight** — 4 persona quotes (one phone-first, one low-vision, one keyboard-only, one sceptical) — one paragraph each pulled from `ratings/*/persona-*.md`.
7. **What to do next** — Box with:
   - "Which variants ship to `final-product/`" (the 23 winners listed as `F##-slug__V< N>.html`)
   - "What's not covered" (any 0-scored missing variants, any tool gap, e.g. "no real browser axe run — mental audit only")
   - **Final line in bold, centred:** `Rating complete — 23 winners declared. Awaiting your next instructions.`
8. **Footer** — `© 2026 Nestlancer` · `Generated {{today}} Asia/Kolkata` · `50 personas × 50 methods × 10 tools · Offline report` · Link to `docs/METHODS-50-MASTER.md`.

### 8.3 Interaction (small, purposeful JS only)

- Light/dark toggle (respects `prefers-color-scheme`, persists).
- Sortable winners table (click `Mean` or `Family` header → re-sort; default F01→F23).
- Filter bar above winners: type "billing" → narrows to F14–F18; `Esc` clears.
- Expand/collapse all families; deep-link via `#F11` hash.
- `prefers-reduced-motion` kills bar-chart animation.

### 8.4 Performance

- ≤150 KB total (HTML+CSS+JS incl. inlined data) before images.
- Images lazy-loaded, explicit `width`/`height`, ≤150 KB per thumbnail; omit thumbnail if no capture was generated rather than hotlink.

---

## 9. FILE TREE YOU WILL PRODUCE

```
client-portal-lab/
  report.html                         ← the showpiece (canonical)
  ratings/
    CONSENSUS.json                    ← global winners (mirrors WINNERS.json shape)
    F01-auth-login/
      matrix.csv
      V1.json … V5.json
      persona-P01.md … persona-P50.md  (or one personas.md)
    F02-auth-register-forgot/
      matrix.csv …
    …
    F23-explore/
      matrix.csv …
  docs/
    RATING-BASELINE.md                ← Gate S inventory of what exists
    PERSONAS-50.md                    ← 50 locked identities
    METHODS-50-MASTER.md              ← 50 methods, 10 tools each, rubric
    DELIVERY-REPORT.md                ← how you rated, what you couldn't, limitations
report.html                           ← copy at repo root (optional but preferred)
docs/                                 ← if repo root report is used
```

> Do not edit `client-portal-lab/index.html` (gallery) — link to `report.html` from it if trivial, otherwise leave it. Never delete other families' records.

---

## 10. GATES — print each, stop on FAIL

### Gate S — Inventory

```
## GATE S — Rating baseline
Variants on disk: <n>/115 · Screenshots opened: 45/45 · HTML snapshots: 55/55 · Families mapped: 23/23
Content frozen per family: YES/NO
Gate: PASS / FAIL
```

### Gate P — Personas

```
## GATE P — 50 personas
Personas created: 50/50 · Distribution met (age/device/a11y/geo): YES/NO
Bias declared per persona: 50/50
Gate: PASS / FAIL
```

### Gate M — Methods

```
## GATE M — 50 methods × ≥10 tools
Methods: 50/50 · Tools per method: ≥10 · Rubric (§4) copied: YES
No invented features without Gate-A endpoint: YES
Gate: PASS / FAIL
```

### Gate R — Ratings

```
## GATE R — Raw ratings
Families rated: 23/23 · Variants rated: <n>/115 · Matrix + JSON per family: YES
Tool evidence per score: YES · Missing variants scored 0: YES
Gate: PASS / FAIL
```

### Gate C — Consensus + Report

```
## GATE C — Consensus + report.html
CONSENSUS.json: YES (23 winners) · report.html renders offline: YES
Winners table 23 rows: YES · Per-family drill-down: 23/23 · A11y (landmarks + keyboard): YES
Final line present: "Awaiting your next instructions.": YES
Gate: PASS / FAIL
```

Do not write `report.html` until S, P, M, R all PASS.

---

## 11. SCORING DISCIPLINE — how to be honest

- **Love the user, grade the variant.** If V3 has no keyboard trap on its drawer but is pretty, T06 forces its score down even if this persona is mouse-primary.
- **Reward report fixes.** A variant that nails C4 (AA badges icon+colour+text), C7 (3-step sign), C8 (one CTA), C10 (grouped activity), C13 (real preview) gets T05/T09 credit. One that ignores them loses.
- **Punish token drift.** Any `#465fff`-outside hue, `bg-white` on card, violet decoration, gradient soup = T04 ≤5.
- **Screenshot doesn't lie.** If the 360px screenshot shows clipped CTA or 2-line truncation that hides ₹, T03 caps the score at 6.
- **Spread is healthy.** If every variant in a family scores 8.5–8.7, you weren't critical enough — revisit your tool notes. Expected spread: ~2.0 points between #1 and #5 in most families.
- **Tie rule:** Equal `MEAN` → higher `methodsWon` wins → if still tied, the variant with fewer `weaknesses` mentioning "blocker" wins. Document the tie-break in `CONSENSUS.json`.

---

## 12. HARD CONSTRAINTS

- **Do not** push, commit, create/switch/rename a branch.
- **Do not** modify `Nestlancer-clients-screenshots/`, `nestlancer-client-pages-html/`, `reports/*`, `backend-api-swagger/*`, `example-demo-prompt/*`.
- **Do not** edit the reference `ui-designing-admin-dashboard/` copy — read it only.
- **Do not** invent portal features, clients, numbers, ₹ totals or screenshots — features come from frozen content + Swagger + report ADDs. Rating tools observe; they don't invent.
- **Do not** generate ratings with a blind loop — each persona's scores must be distinguishable by bias (prove it: two personas rating the same family must disagree by ≥0.8 on at least one variant).
- **Do not** ship `report.html` that fetches data at runtime from disk — inline the data; offline means offline.
- **Do not** claim browser axe/Lighthouse runs you didn't run — if you mentally audited, say "mental axe audit — no Chromium binary" in `DELIVERY-REPORT.md` Limitations. Honesty > theatre.
- **Do not** ask the user for missing files — missing variant = score 0, record it, move on.
- **Do not** leave the task without the final line in both `report.html` and the terminal output: `Rating complete — 23 winners declared. Awaiting your next instructions.`

---

## 13. COMPLETION CHECKLIST

- [ ] Gate S PASS — `docs/RATING-BASELINE.md` (every family ↔ variant ↔ screenshot)
- [ ] Gate P PASS — `docs/PERSONAS-50.md` (50/50 with distribution met)
- [ ] Gate M PASS — `docs/METHODS-50-MASTER.md` (50 methods × ≥10 tools, rubric, bias weights)
- [ ] Gate R PASS — `ratings/<FAMILY>/matrix.csv` + `ratings/<FAMILY>/V*.json` + persona narratives (23 families, all variants on disk, missing=0)
- [ ] Gate C PASS — `ratings/CONSENSUS.json` + `client-portal-lab/report.html` (+ repo-root copy)
- [ ] `report.html` — offline, inline data, sortable winners table (23 rows), 23 family drill-downs, method+persona spotlights, a11y + light/dark + 360-1440 clean, final "Awaiting your next instructions." line
- [ ] `docs/DELIVERY-REPORT.md` — file paths, run command (`python3 -m http.server 8130`), verification + explicit limitations (what was not browser-captured, what was mental audit)
- [ ] Terminal final message: `Rating complete — 23 winners declared. Awaiting your next instructions.`

---

*End of rating prompt. Start at §3 Step 1. Print every gate block. Rate with evidence. Ship the report, then wait.*
