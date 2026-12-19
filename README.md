# mergen-closed

The page mergen.finance shows while Mergen is closed (from 19 December 2026): one static closed
page (`index.html`, also served as `404.html` for every other path) and the four legal texts in
Turkish and English at the paths they had on the live site (`/tr/gizlilik`, `/tr/kvkk`,
`/tr/cerez-politikasi`, `/tr/sartlar` and the same under `/en/`).

Static files only: no build step (`.nojekyll`), no scripts, no trackers. Served by GitHub Pages
from the `main` branch root; the custom domain is in `CNAME`.
