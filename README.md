# Aurora's Family Kitchen · Tamal Factory: demo website

Concept site for **Aurora's Family Kitchen**, inside Family Food Mart, 205 Sonterra Blvd Suite 200, Jarrell, TX 76537, (972) 971-7216.
Live: https://corbancarroll-1.github.io/auroras-family-kitchen-demo/

## The pitch
4.7★ from 218 reviews, but Google's **Menu** link points to aurorasfamilykitchen.com, which shows Wix's "This domain isn't connected to a site" page. Every hungry Jarrell newcomer who taps it hits a dead end. This site fixes that with the full menu, holiday tamale requests (demo form), hours with live open/closed, and call-in buttons.

## Real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.7★ / 218 reviews, hours Tue–Fri 10–8, Sat 9–8, Sun 9–7, Mon closed | Google Maps (Dec 2026) |
| Dead Wix domain | Checked in browser, Dec 2026 |
| Birria and torta menu | Aurora's printed menu (photo on Google Maps) |
| "Tamal Factory", Sazón Tradicional, tamales/barbacoa/menudo | Aurora's own signs and flyer |
| Prices, tamale flavors, barbacoa/menudo days | **Not found: confirm** |
| Tamale request form | **Demo**, sends nothing |
| Photos | Aurora's Google Maps listing |

Look: Young Serif + Manrope, maroon / marigold / husk, stacked photo cards.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL OFL, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. JSON data is validated before use and rendered with `textContent` only. Demo forms validate on the client, have a honeypot, and send nothing.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled fields with inline errors, count-ups announce the final number only, pausable ticker, all motion off under `prefers-reduced-motion`. axe-core (WCAG 2.1 A/AA): 0 violations, desktop and 390px mobile, no horizontal scroll.
- Live open/closed status in Central Time from `data/hours.json` (where present): the owner edits one file.

## Before going live
- Confirm everything marked Confirm / Demo / Prices to add on the page.
- Swap Google Maps customer photos (or illustrations) for the business's own.
- Wire any form to a real endpoint and add its host to `connect-src` / `form-action`.
