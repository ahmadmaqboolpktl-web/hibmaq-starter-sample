# Test report: Starter sample (Monsoon Brew Café)

Method: browser click-through on local server (http://localhost:8790/starter/),
1440px and 390px. Playwright not installed (would need npm downloads).

| ID | Case | Result |
| --- | --- | --- |
| F01-H1 | Every WhatsApp button opens wa.me with a prefilled message | pass (hrefs checked) |
| F01-H2 | Call link is tel:+91… | pass |
| F02-H1 | Nav anchors scroll to About / Menu / Visit, active link underlined | pass |
| F02-E1 | Mobile 390px: hamburger opens, link click and Escape close it | pass |
| F03-H1 | Menu tabs switch panels (click) | pass |
| F03-E1 | Tabs keyboard: arrows / Home / End | implemented, not hand-tested |
| F04-H1 | Open/closed status and today's row from IST time | pass (showed "Open now · until 9 PM") |
| G-1 | No horizontal overflow at 390px | pass (scrollWidth 390) |
| G-2 | Console errors | none |
| G-3 | Contrast, all token pairs | 18 pairs, 0 AA failures |

## Bugs found and fixed

- S3: menu price showed left of item name on desktop (grid placement). Fixed.
- S4: hero status chip shared a line with the eyebrow. Fixed.
- S4: "12 brews" stat did not match the 10 drinks on the menu. Fixed to 10.

## v2 premium refresh (references: navbar.gallery oncourse-ai, supahero chipsa, cta.gallery native.security, footer.design terrafirma)

| ID | Case | Result |
| --- | --- | --- |
| N-1 | Desktop: "Menu" opens the floating bar into a mega panel (quick links + 3 menu columns) | pass |
| N-2 | Mega item click selects matching menu tab and closes panel | pass (Cold Brew → Cold tab) |
| N-3 | Mobile 390px: burger opens accordion card; "Cold" selects tab and closes | pass |
| N-4 | Outside click / Escape closes panel | implemented, Escape not hand-tested this round |
| H-1 | Hero headline, side copy and CTA do not overlap at 1440px | pass after fix |
| H-2 | Hills visible in first screen at 1440x900 and 390x844 | pass after fix |
| C-1 | CTA topographic layers, no seam | pass after fix |
| F-1 | Footer wordmark fits width (JS fit) at 1440 and 390 | pass after fix |
| G-1 | No horizontal overflow at 390px | pass |
| G-2 | Console errors | none |
| G-3 | Contrast | 21 pairs, 0 AA failures |

Bugs fixed: headline overlapped side copy (S3), bean covered CTA button (S3),
hills below the fold (S4), CTA waves flat + seam (S4), footer wordmark cut off (S3),
nets overlapping footer headline (S4), mobile hills too thin (S4), "10 coffees" label (S4).
