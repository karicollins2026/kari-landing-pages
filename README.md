# karicollinsrealtor.com

Kari Collins' landing pages. Plain HTML, no build step. Hosted on Netlify (free plan, which allows business use).

| Page | File |
| --- | --- |
| `/` | `index.html` |
| `/hot-sheet` | `hot-sheet.html` (Eastwood Realtor hot sheet) |
| `/disclosures` | `disclosures.html` (incentive and financing disclosures) |

Netlify serves `/hot-sheet` from `hot-sheet.html` automatically (`vercel.json` does the same if the site ever moves to Vercel).
To update the hot sheet, replace `hot-sheet.html` and commit to `main`; Netlify redeploys automatically.
