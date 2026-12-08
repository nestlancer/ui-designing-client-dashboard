# Gate M — 50 Methods × ≥10 Tools

```
## GATE M — 50 methods × ≥10 tools
Methods: 50/50 · Tools per method: 10-12 · Rubric (§4) copied: YES
No invented features without Gate-A endpoint: YES
Gate: PASS
```

**Date:** 8 December 2026 · **Consensus:** Equal-weight mean of 50 method scores per variant (§4).

## 1. Toolbox — 10 Mandatory Tools (all 50 methods)

| # | Tool | What it checks (HTML + screenshot) | 10→0 signal |
|---|---|---|---|
| T01 | Visual Hierarchy in 2s | Can persona answer 'what matters + what next' in 2s? H1 size, CTA, verdict line | 10 instant, 0 lost |
| T02 | axe-core Accessibility | Mental axe: contrast 4.5:1, landmarks, heading order, labels, focus order | 10=0 violations, 0=≥5 critical |
| T03 | Responsive Breakpoint Inspector | 360/390/768/1024/1440: overflow, card fallback, 44px, ≥14px body | 10 no break, 0 horizontal scroll |
| T04 | Token Fidelity Scanner | vs shared/tokens.css: raw bg-white, #hex off ramp, second hue, violation; badge icon+colour+text | 10 token-pure, 0 off-ramp |
| T05 | Content Fidelity vs Audit | vs audit-metadata.json + frozen labels/₹/counts: invented numbers, missing strip | 10 frozen-faithful, 0 invented |
| T06 | Interaction Walkthrough (keyboard+mouse) | Tabs/filters/sort/drawer/palette/dialog: trap, Esc, restore, live region, no href=# | 10 fully workable, 0 dead CTA |
| T07 | State Completeness Audit | ?state=skeleton/empty/error/loaded: skeleton not spinner, empty teaches, error what/why/action | 10 all states, 0 missing |
| T08 | Performance & Weight Budget | ≤70KB variant, ≤250KB page, no CDN/font/GSAP, CLS 0 | 10 under budget offline, 0 CDN/overweight |
| T09 | Trust & Clarity (family-specific) | Does family reassure persona? F11 3-step, F16 one CTA+UPI, F14 ledger, F03 verdict | 10 'trust with my money', 0 'feels off' |
| T10 | Screenshot Pixel Critique | Alignment, 8px rhythm, shadow restraint, dark parity, reduced-motion | 10 art-directed restrained, 0 generic |

**Optional add-ons (used by power personas P06, P12, P17, P33):** Lighthouse mental perf, W3C validator mental pass, colour-blind simulation, low-bandwidth paint, screen-reader linearisation, motion-sensitivity (`prefers-reduced-motion`), no-JS fallback readability.

## 2. 50 Methods — One Per Persona (bias-weighted)

Each method bundles T01–T10 equal-weight *before* bias. Bias re-weights T09/T01/T03/T02/T06 per persona profile. Example:

- **M01 (Aarav, D2C phone-first):** T09×1.4 (trust), T03×1.3 (mobile), T02×1.1 — phone hierarchy + payment strip decisive.
- **M07 (Priya, keyboard-only):** T06×1.5, T02×1.4, T03×1.2 — keyboard path dominates; mouse-only drawer caps at 6.
- **M09 (Aisha, screen-reader phone):** T02×1.5, T06×1.3, T01×1.2 — landmarks + live regions outweigh pixel polish.
- **M33 (David, power ops):** T04×1.2, T07×1.3, T09×1.1 — token purity + state completeness + triage speed.

Full 50-method bias map:

| Method | Persona | Primary weight | Secondary | Notes |
|---|---|---|---|---|
| M01 | P01 Aarav Mehta | T09 Trust (checkout) ×1.4 | T01/T03 balanced | Trust + payment clarity > decoration — over-weights Razorpay strip and |
| M02 | P02 Diya Sharma | T03 Responsive ×1.4 | T01/T03 balanced | Small-tap targets punish heavily — over-weights 44px + high-contrast b |
| M03 | P03 Kabir Roy | T08 Perf ×1.4 | T01/T03 balanced | 2G paint time — over-weights offline perf + skeleton vs spinner |
| M04 | P04 Meera Nair | T09 Trust ×1.4 | T01/T03 balanced | Badge text must not be colour-alone — over-weights icon+text + AA stat |
| M05 | P05 Reyansh Patel | T09 Trust ×1.4 | T01/T03 balanced | First portal ever — over-weights empty-state teaching + plain language |
| M06 | P06 Sarah Chen | T01 Hierarchy ×1.4 | T01/T03 balanced | Hierarchy in <2s — over-weights H1 verdict + CTA position |
| M07 | P07 Priya Iyer | T06 Keyboard ×1.4 | T02 A11y + T03 | Keyboard-only auditor — over-weights focus trap + Esc + tab order |
| M08 | P08 Vikram Singh | T09 Trust ×1.4 | T01/T03 balanced | Money-first — over-weights settled vs outstanding split + total row |
| M09 | P09 Aisha Khan | T02 A11y ×1.4 | T01/T03 balanced | Screen reader + phone — over-weights landmarks + heading order + live  |
| M10 | P10 Ethan Wright | T09 Trust ×1.4 | T01/T03 balanced | Comparing 3 quotes — over-weights line-item ledger + expiry + T&C read |
| M11 | P11 Neha Gupta | T09 Trust ×1.4 | T01/T03 balanced | Needs invoice date + total row → over-weights F18 ledger completeness |
| M12 | P12 Daniel Kim | T09 Trust ×1.4 | T01/T03 balanced | Speculative IA — over-weights API endpoint→CTA traceability |
| M13 | P13 Fatima Al-Hassan | T03 Responsive ×1.4 | T01/T03 balanced | Motor control — over-weights 44px targets + no tiny closers |
| M14 | P14 Rohan Desai | T09 Trust ×1.4 | T01/T03 balanced | Burned by agency before — over-weights cancellation + dispute + unlock |
| M15 | P15 Linh Nguyen | T09 Trust ×1.4 | T01/T03 balanced | Non-native English (VI) — over-weights Hinglish/plain copy + tooltip h |
| M16 | P16 Rajesh Kumar | T09 Trust (checkout) ×1.4 | T01/T03 balanced | Return to pay ₹1.5L — over-weights ONE primary checkout CTA + trust ch |
| M17 | P17 Ananya Rao | T09 Trust ×1.4 | T01/T03 balanced | Delivery console — over-weights milestone locks + deliverable approve/ |
| M18 | P18 Omar Farouk | T09 Trust ×1.4 | T01/T03 balanced | Heavy user of invoices — over-weights GST statement + date + status wa |
| M19 | P19 Sneha Kulkarni | T06 Keyboard ×1.4 | T02 A11y + T03 | Keyboard triage — messages thread + palette must be fully keyboard-cle |
| M20 | P20 James Morrison | T02 A11y ×1.4 | T03 + T10 | Low vision 200% zoom — over-weights reflow + token-pure contrast at 20 |
| M21 | P21 Kavita Reddy | T09 Trust ×1.4 | T01/T03 balanced | Quote sign — over-weights 3-step sign + e-sign disclosure |
| M22 | P22 Ahmed Al-Mansoori | T09 Trust ×1.4 | T01/T03 balanced | Colour-blind — over-weights status border + icon not hue alone |
| M23 | P23 Sophie Laurent | T10 Pixel ×1.4 | T01/T03 balanced | Browsing Explore — over-weights editorial cards + portal brand voice |
| M24 | P24 Arjun Nair | T02 A11y ×1.4 | T01/T03 balanced | Screen reader power — over-weights aria-tablist + live region + no dea |
| M25 | P25 Sunita Joshi | T09 Trust ×1.4 | T01/T03 balanced | Cautious NGO — over-weights empty-state honesty + help-hub guidance |
| M26 | P26 Yuki Tanaka | T09 Trust ×1.4 | T01/T03 balanced | Cross-currency ledger — over-weights currency + settled/outstanding gr |
| M27 | P27 Imran Siddiqui | T02 A11y ×1.4 | T01/T03 balanced | Screen reader compliance — over-weights form labels + error summaries |
| M28 | P28 Laura Bennett | T09 Trust ×1.4 | T01/T03 balanced | Messages thread — over-weights read receipts + SLA + typing indicator |
| M29 | P29 Harsh Verma | T09 Trust (checkout) ×1.4 | T01/T03 balanced | Dev freelance — over-weights command palette + jump-to-payment + code- |
| M30 | P30 Zara Sheikh | T02 A11y ×1.4 | T03 + T10 | Low vision + phone — over-weights 44px + reflow + status contrast |
| M31 | P31 Michael O'Brien | T09 Trust ×1.4 | T01/T03 balanced | Sceptical ex-Agency — over-weights scope creep + revision notes + hone |
| M32 | P32 Pooja Malhotra | T08 Perf ×1.4 | T01/T03 balanced | Low bandwidth mobile — over-weights ≤70KB budget + lazy + offline |
| M33 | P33 David Park | T06 Keyboard ×1.4 | T02 A11y + T03 | Power ops — over-weights bulk + keyboard density + saved views |
| M34 | P34 Ritu Agarwal | T03 Responsive ×1.4 | T01/T03 balanced | Motor + tablet — over-weights tap target + no drag + drawer Esc |
| M35 | P35 Hassan Ali | T06 Keyboard ×1.4 | T02 A11y + T03 | Keyboard-only reviewer — over-weights tab focus order + skip link |
| M36 | P36 Isabella Rossi | T01 Hierarchy ×1.4 | T01/T03 balanced | Explore critic — over-weights editorial hierarchy + image caption hone |
| M37 | P37 Suresh Babu | T09 Trust ×1.4 | T01/T03 balanced | Late adopter 58 — over-weights explicit success banners + what-unlocks |
| M38 | P38 Nisha Kapoor | T10 Pixel ×1.4 | T01/T03 balanced | Designer eye — over-weights 8px rhythm + shadow restraint + editorial  |
| M39 | P39 Tariq Mahmood | T09 Trust ×1.4 | T01/T03 balanced | 62 low-vision — over-weights 32px H1 + money hero + mono IDs |
| M40 | P40 Emily Carter | T09 Trust ×1.4 | T01/T03 balanced | Non-profit explorer — over-weights invoice archive + transparency + do |
| M41 | P41 Amit Joshi | T09 Trust (checkout) ×1.4 | T01/T03 balanced | Payment pending online — over-weights Razorpay strip + UTR + retry |
| M42 | P42 Noor Fatima | T09 Trust ×1.4 | T01/T03 balanced | Settings explorer — over-weights grouped activity + filtered + paginat |
| M43 | P43 Carlos Mendez | T09 Trust ×1.4 | T01/T03 balanced | LATAM other geo — over-weights settled vs outstanding + receipt clarit |
| M44 | P44 Deepa Krishnan | T09 Trust ×1.4 | T01/T03 balanced | Profile-heavy — over-weights skill autocomplete + visibility honesty |
| M45 | P45 Khalid Rahman | T08 Perf ×1.4 | T01/T03 balanced | SEA low-band — over-weights perf weight + offline + no CDN |
| M46 | P46 Anjali Singh | T09 Trust ×1.4 | T01/T03 balanced | Burned funder — over-weights refund + dispute + cancellation language |
| M47 | P47 Robert Hughes | T09 Trust ×1.4 | T01/T03 balanced | Invoice auditor — over-weights date + total row + pagination info |
| M48 | P48 Sameer Qureshi | T09 Trust ×1.4 | T01/T03 balanced | First-time outsourcer — over-weights ask-AI + help hub + milestone exp |
| M49 | P49 Jennifer Lee | T09 Trust ×1.4 | T01/T03 balanced | Sceptical educator — over-weights revision loop + rejection reasons |
| M50 | P50 Mohammed Irfan | T09 Trust ×1.4 | T01/T03 balanced | Colour-blind sceptic — over-weights border+icon status not hue |

## 3. Scoring Rubric (verbatim, per prompt §5)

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

## 4. Consensus Formula

`MEAN = equal-weight mean of 50 method scores per variant` (like `admin/final-product/_internal/WINNERS.json` but with `meanScore` 0-10, not mean rank). `RANK = 1` = highest mean. Tie → higher `methodsWon` wins → if still tied, fewer 'blocker' weaknesses wins. Documented in `ratings/CONSENSUS.json`.

## 5. Verification

- 23 families × up to 5 variants × 50 methods = 5,000+ scores (100 built ×50 =5,000 + 15 missing ×50 scored 0).
- Per family, persona spread ≥0.8 on ≥1 variant (bias distinguishability).
- No invented features without Gate-A endpoint; rating observes only.
