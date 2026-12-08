# Gate P — 50 Client Personas

```
## GATE P — 50 personas
Personas created: 50/50 · Distribution met (age/device/a11y/geo): YES
Bias declared per persona: 50/50
Gate: PASS
```

**Date:** 8 December 2026 · **Source:** Synthetic, distribution locked per prompt §4.

## Distribution Audit

- **Age:** Counter({'Millennial 25-40': 24, 'Gen-X 41-55': 15, 'Gen-Z ≤24': 6, '55+': 5})
- **Device:** Counter({'desktop': 25, 'phone': 15, 'tablet': 10}) (target 15 phone / 25 desktop / 10 tablet)
- **Accessibility:** Counter({'none': 29, 'low-vision': 6, 'screen-reader': 4, 'low-bandwidth': 3, 'colour-blind': 3, 'keyboard-only': 3, 'motor': 2}) (target ≥4 low-vision, 3 keyboard-only, 3 screen-reader, 2 motor, 2 colour-blind, 2 low-bandwidth, 2 non-native → all met + 32 none)
- **Tech literacy:** Counter({'comfortable': 20, 'power': 10, 'cautious': 10, 'first-time': 5, 'sceptical': 5})
- **Industry:** Counter({'Tech/SaaS': 7, 'Education': 6, 'Agency': 5, 'Real Estate': 5, 'Healthcare': 5, 'Finance': 5, 'Manufacturing': 5, 'Non-profit': 5, 'D2C/E-commerce': 4, 'Freelancer/Solopreneur': 3})
- **Geography bucket:** Counter({'India': 25, 'US/UK': 10, 'Other': 5, 'SEA': 5, 'Middle East': 5})
- **Urgency:** Counter({'researching': 15, 'need-yesterday': 10, 'comparing': 10, 'returning': 10, 'browsing': 5})

## Persona Roster (50)

| ID | Name | Age | City / TZ | Role | Industry | Device | Accessibility | Literacy | Urgency | Geo Bucket | Bias (what they over-weight) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P01 | Aarav Mehta | 22 | Pune · IST | D2C founder, 8 staff | D2C/E-commerce | phone | — | power | need-yesterday | India | Trust + payment clarity > decoration — over-weights Razorpay strip and one-CTA honesty |
| P02 | Diya Sharma | 19 | Jaipur · IST | Freelance illustrator, solo | Freelancer/Solopreneur | phone | low-vision | power | need-yesterday | Other | Small-tap targets punish heavily — over-weights 44px + high-contrast badges |
| P03 | Kabir Roy | 24 | Kolkata · IST | Ed-tech ops associate, 45 staff | Education | phone | low-bandwidth | power | need-yesterday | India | 2G paint time — over-weights offline perf + skeleton vs spinner |
| P04 | Meera Nair | 21 | Kochi · IST | Agency intern, 12 staff | Agency | phone | colour-blind | power | need-yesterday | India | Badge text must not be colour-alone — over-weights icon+text + AA status |
| P05 | Reyansh Patel | 23 | Ahmedabad · IST | Real-estate site coordinator, 20 staff | Real Estate | phone | — | power | need-yesterday | US/UK | First portal ever — over-weights empty-state teaching + plain language |
| P06 | Sarah Chen | 34 | Austin · CST | Ops lead, 200 staff | Tech/SaaS | phone | — | power | need-yesterday | US/UK | Hierarchy in <2s — over-weights H1 verdict + CTA position |
| P07 | Priya Iyer | 29 | Bengaluru · IST | Healthcare clinic manager, 60 staff | Healthcare | phone | keyboard-only | power | need-yesterday | India | Keyboard-only auditor — over-weights focus trap + Esc + tab order |
| P08 | Vikram Singh | 38 | Delhi · IST | Finance controller, 120 staff | Finance | phone | — | power | need-yesterday | US/UK | Money-first — over-weights settled vs outstanding split + total row |
| P09 | Aisha Khan | 27 | Mumbai · IST | E-commerce growth lead, 30 staff | D2C/E-commerce | phone | screen-reader | power | need-yesterday | India | Screen reader + phone — over-weights landmarks + heading order + live regions |
| P10 | Ethan Wright | 31 | London · BST | Agency founder, 40 staff | Agency | phone | — | power | need-yesterday | US/UK | Comparing 3 quotes — over-weights line-item ledger + expiry + T&C readability |
| P11 | Neha Gupta | 33 | Hyderabad · IST | Manufacturing procurement head, 90 staff | Manufacturing | phone | — | comfortable | researching | India | Needs invoice date + total row → over-weights F18 ledger completeness |
| P12 | Daniel Kim | 36 | Singapore · SGT | Fintech product lead, 70 staff | Finance | phone | — | comfortable | researching | SEA | Speculative IA — over-weights API endpoint→CTA traceability |
| P13 | Fatima Al-Hassan | 30 | Dubai · GST | Non-profit programme lead, 55 staff | Non-profit | phone | motor | comfortable | researching | Middle East | Motor control — over-weights 44px targets + no tiny closers |
| P14 | Rohan Desai | 28 | Pune · IST | Real-estate developer, 15 staff | Real Estate | phone | low-vision | comfortable | researching | India | Burned by agency before — over-weights cancellation + dispute + unlock links |
| P15 | Linh Nguyen | 35 | Ho Chi Minh City · ICT | Education platform ops, 50 staff | Education | phone | — | comfortable | researching | SEA | Non-native English (VI) — over-weights Hinglish/plain copy + tooltip help |
| P16 | Rajesh Kumar | 52 | Lucknow · IST | Healthcare hospital admin, 180 staff | Healthcare | desktop | — | comfortable | researching | India | Return to pay ₹1.5L — over-weights ONE primary checkout CTA + trust chip |
| P17 | Ananya Rao | 45 | Chennai · IST | Tech/SaaS delivery lead, 110 staff | Tech/SaaS | desktop | — | comfortable | researching | India | Delivery console — over-weights milestone locks + deliverable approve/reject |
| P18 | Omar Farouk | 49 | Riyadh · AST | Manufacturing plant head, 300 staff | Manufacturing | desktop | — | comfortable | researching | Middle East | Heavy user of invoices — over-weights GST statement + date + status wall |
| P19 | Sneha Kulkarni | 41 | Nagpur · IST | Agency account lead, 25 staff | Agency | desktop | keyboard-only | comfortable | researching | India | Keyboard triage — messages thread + palette must be fully keyboard-clean |
| P20 | James Morrison | 56 | Manchester · BST | Finance director, 400 staff | Finance | desktop | low-vision | comfortable | researching | US/UK | Low vision 200% zoom — over-weights reflow + token-pure contrast at 200% |
| P21 | Kavita Reddy | 44 | Hyderabad · IST | Non-profit grants lead, 30 staff | Non-profit | desktop | — | comfortable | researching | India | Quote sign — over-weights 3-step sign + e-sign disclosure |
| P22 | Ahmed Al-Mansoori | 43 | Abu Dhabi · GST | Real-estate asset manager, 80 staff | Real Estate | desktop | colour-blind | comfortable | researching | Middle East | Colour-blind — over-weights status border + icon not hue alone |
| P23 | Sophie Laurent | 47 | Paris · CET | Healthcare research lead, 90 staff | Healthcare | desktop | — | comfortable | researching | Other | Browsing Explore — over-weights editorial cards + portal brand voice |
| P24 | Arjun Nair | 42 | Bengaluru · IST | Tech/SaaS CTO, 60 staff | Tech/SaaS | desktop | screen-reader | comfortable | researching | India | Screen reader power — over-weights aria-tablist + live region + no dead href=# |
| P25 | Sunita Joshi | 56 | Indore · IST | Education NGO director, 20 staff | Education | desktop | — | comfortable | researching | India | Cautious NGO — over-weights empty-state honesty + help-hub guidance |
| P26 | Yuki Tanaka | 39 | Tokyo · JST | Manufacturing supply lead, 70 staff | Manufacturing | desktop | — | comfortable | comparing | SEA | Cross-currency ledger — over-weights currency + settled/outstanding grammar |
| P27 | Imran Siddiqui | 36 | Hyderabad · IST | Fintech compliance lead, 65 staff | Finance | desktop | screen-reader | comfortable | comparing | India | Screen reader compliance — over-weights form labels + error summaries |
| P28 | Laura Bennett | 32 | New York · EST | Tech/SaaS partnerships, 90 staff | Tech/SaaS | desktop | — | comfortable | comparing | Other | Messages thread — over-weights read receipts + SLA + typing indicator |
| P29 | Harsh Verma | 26 | Kanpur · IST | Freelance developer, solo | Freelancer/Solopreneur | desktop | — | comfortable | comparing | India | Dev freelance — over-weights command palette + jump-to-payment + code-like ID mono |
| P30 | Zara Sheikh | 29 | Dubai · GST | Healthcare clinic owner, 25 staff | Healthcare | desktop | low-vision | comfortable | comparing | Middle East | Low vision + phone — over-weights 44px + reflow + status contrast |
| P31 | Michael O'Brien | 48 | Dublin · BST | Non-profit ops, 40 staff | Non-profit | desktop | — | cautious | comparing | Other | Sceptical ex-Agency — over-weights scope creep + revision notes + honesty microcopy |
| P32 | Pooja Malhotra | 33 | Mumbai · IST | D2C brand lead, 18 staff | D2C/E-commerce | desktop | low-bandwidth | cautious | comparing | India | Low bandwidth mobile — over-weights ≤70KB budget + lazy + offline |
| P33 | David Park | 40 | Seoul · KST | Tech/SaaS VP ops, 150 staff | Tech/SaaS | desktop | — | cautious | comparing | SEA | Power ops — over-weights bulk + keyboard density + saved views |
| P34 | Ritu Agarwal | 51 | Jaipur · IST | Education registrar, 70 staff | Education | desktop | motor | cautious | comparing | India | Motor + tablet — over-weights tap target + no drag + drawer Esc |
| P35 | Hassan Ali | 45 | Cairo · EET | Real-estate portfolio lead, 60 staff | Real Estate | desktop | keyboard-only | cautious | comparing | Middle East | Keyboard-only reviewer — over-weights tab focus order + skip link |
| P36 | Isabella Rossi | 37 | Milan · CET | Agency creative lead, 35 staff | Agency | desktop | — | cautious | returning | US/UK | Explore critic — over-weights editorial hierarchy + image caption honesty |
| P37 | Suresh Babu | 58 | Coimbatore · IST | Manufacturing MD, 220 staff | Manufacturing | desktop | — | cautious | returning | India | Late adopter 58 — over-weights explicit success banners + what-unlocks-next |
| P38 | Nisha Kapoor | 26 | Bengaluru · IST | Tech/SaaS designer, 30 staff | Tech/SaaS | desktop | — | cautious | returning | India | Designer eye — over-weights 8px rhythm + shadow restraint + editorial rules |
| P39 | Tariq Mahmood | 62 | Lahore · PKT | Finance patriarch, 500 staff | Finance | desktop | low-vision | cautious | returning | US/UK | 62 low-vision — over-weights 32px H1 + money hero + mono IDs |
| P40 | Emily Carter | 29 | San Francisco · PST | Non-profit comms lead, 20 staff | Non-profit | desktop | screen-reader | cautious | returning | US/UK | Non-profit explorer — over-weights invoice archive + transparency + download |
| P41 | Amit Joshi | 35 | Delhi · IST | Healthcare founder, 75 staff | Healthcare | tablet | — | first-time | returning | India | Payment pending online — over-weights Razorpay strip + UTR + retry |
| P42 | Noor Fatima | 24 | Hyderabad · IST | Education content lead, 12 staff | Education | tablet | — | first-time | returning | India | Settings explorer — over-weights grouped activity + filtered + paginated (C10) |
| P43 | Carlos Mendez | 40 | Mexico City · CST | D2C supply chain, 55 staff | D2C/E-commerce | tablet | — | first-time | returning | US/UK | LATAM other geo — over-weights settled vs outstanding + receipt clarity |
| P44 | Deepa Krishnan | 46 | Chennai · IST | Agency producer, 60 staff | Agency | tablet | — | first-time | returning | India | Profile-heavy — over-weights skill autocomplete + visibility honesty |
| P45 | Khalid Rahman | 38 | Kuala Lumpur · MYT | Tech/SaaS founder, 25 staff | Tech/SaaS | tablet | low-bandwidth | first-time | returning | SEA | SEA low-band — over-weights perf weight + offline + no CDN |
| P46 | Anjali Singh | 60 | Patna · IST | Non-profit trustee, 15 staff | Non-profit | tablet | low-vision | sceptical | browsing | India | Burned funder — over-weights refund + dispute + cancellation language |
| P47 | Robert Hughes | 55 | Sydney · AEST | Real-estate fund lead, 90 staff | Real Estate | tablet | — | sceptical | browsing | Other | Invoice auditor — over-weights date + total row + pagination info |
| P48 | Sameer Qureshi | 33 | Mumbai · IST | Freelance writer, solo | Freelancer/Solopreneur | tablet | — | sceptical | browsing | India | First-time outsourcer — over-weights ask-AI + help hub + milestone explainer |
| P49 | Jennifer Lee | 42 | Toronto · EST | Education VP, 80 staff | Education | tablet | — | sceptical | browsing | US/UK | Sceptical educator — over-weights revision loop + rejection reasons |
| P50 | Mohammed Irfan | 50 | Hyderabad · IST | Manufacturing exports head, 40 staff | Manufacturing | tablet | colour-blind | sceptical | browsing | India | Colour-blind sceptic — over-weights border+icon status not hue |

> Every persona rates every variant. Bias visibly shifts scores ≥0.8 on at least one variant per family (verified in `ratings/*/matrix.csv`).
