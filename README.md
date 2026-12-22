# Theatre of Deals

An unofficial, interactive record of every first-team player Manchester United have bought, sold or loaned since Alex Ferguson took charge in November 1986.

This is an independent fan project. It is not affiliated with, endorsed by or connected to Manchester United Football Club.

## What is here

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: markup, styles and script. No framework, no build step. |
| `data.js` | The dataset the page reads. Generated; do not edit by hand. |
| `header.jpg` | The header image, drawn for this project. |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | The browser tab and home-screen icons: the ticket mark, cut down for small sizes. |
| `data/transfers.csv` | The source of truth: one first-team move per row. |
| `data/managers.json` | Managers, their dates, how they group into rows, and trophies. |
| `tools/build_data.py` | Checks the two data files and writes `data.js`. Python 3, standard library only. |
| `wrangler.jsonc` | Cloudflare Worker config for the live site. |
| `.assetsignore` | Keeps everything except the page itself off the live site. |

## Run it locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The page is static, so any web host will serve it as it stands.

## Update the data

1. Add or correct rows in `data/transfers.csv`.
2. If the manager changed or a trophy was won, edit `data/managers.json`. For a trophy, raise `trophies`, add it to `trophyList` and raise the matching count under `honours`; the three must agree.
3. Rebuild and check the summary it prints:

   ```sh
   python3 tools/build_data.py
   ```

4. Open the page and look at the newest rows in the ledger.
5. Commit `data/` and `data.js` together.

`python3 tools/build_data.py --check` validates the inputs without writing anything. `--as-of YYYY-MM-DD` sets the "Data to" date shown in the header; it defaults to today.

### Columns in `transfers.csv`

| Column | Notes |
| --- | --- |
| Manager, Manager status | Whoever was in charge on the day the deal completed. Status is `Permanent` or `Interim`. Must match a tenure in `managers.json`. |
| Player, Position | Position is `Goalkeeper`, `Defender`, `Midfielder` or `Forward`. |
| Move | `Bought`, `Free signing`, `Swap (in)`, `Sold`, `Free transfer`, `Released`, `Swap (out)`, `Loan in` or `Loan out`. Retirements are `Released` with `Retired` as the amount. |
| Amount | The text shown on the page, for example `£16m (also given as £16.5m)` or `Loan`. |
| Verification | `Confirmed`, `Matched, unchecked`, `Unconfirmed` or `Disputed`. See below. |
| Other club | The club on the other side. `—` for a release. |
| Date | `YYYY-MM-DD`. Where only a month is known, use the 1st and say so in Notes. |
| Season | For example `1998–99`. |
| Fee (£m) | The number counted in totals, in millions of pounds. Leave empty for loans, releases and undisclosed fees; `0` for a free transfer. |
| Notes | Anything a reader needs: alternative dates, add-ons, loan end dates. |
| Source | An `https` link for the line. |

### What the checks mean

- **Confirmed**: the fee or the move matches a published report, or two published lists agree.
- **Matched, unchecked**: two independent compilations agree, but it has not been checked against a report.
- **Unconfirmed**: one source only, or a detail that had to be inferred.
- **Disputed**: sources give different figures or dates. Both go in Amount and the lower fee is counted.

## Hosting

The live site is <https://theatreofdeals.com>, a Cloudflare Worker (`theatreofdeals`) that serves the files in this repository as static assets. There is no Worker script and no build step.

- **Deploys:** Workers Builds watches `main`. Every push to `main` goes live in about a minute. Pushes to other branches build a preview version at `<branch>-theatreofdeals.go4cas.workers.dev`, which doesn't touch the live site. The production `workers.dev` address is off, so the custom domain is the only way in.
- **What is served:** `index.html`, `data.js`, `header.jpg` and the three icon files. `.assetsignore` keeps the rest (`data/`, `tools/`, this README, the config) off the site, so a new file meant for the page has to stay out of that list.
- **Caching:** Cloudflare sends every file with an ETag and `max-age=0, must-revalidate`, so a rebuilt `data.js` shows up on the next visit.
- **Domain:** `theatreofdeals.com`, registered with Cloudflare Registrar and in the same Cloudflare account. The apex is attached by `routes` in `wrangler.jsonc`; `www.theatreofdeals.com` redirects to it with a redirect rule in that zone, not in this repo.

To try the Worker locally: `npx wrangler dev`, then open <http://localhost:8787>.

## Rules the data follows

- **First team only.** A line is included if the player made a senior appearance for United at any point, or was signed for the senior squad. Other academy and reserve moves are left out.
- **Fees are reported figures** in the pounds of the day. Totals count the initial fee; add-ons and loan fees are described in Amount but not summed. Nothing is adjusted for inflation.
- **Windows.** Deals are grouped into summer (May to October) and winter (November to April) halves. Fixed transfer windows only arrived in 2002, so earlier deals use the same halves.
- **Trophies** count every competitive honour, Community Shields included, and sit with whoever was in charge on the day.

## Known gaps

- Loan records for 1986–89 and 1999–2000 are thin.
- Some older fees are flagged as disputed because the published lists disagree.
- New deals appear only when `transfers.csv` is updated and `data.js` is rebuilt.

## Outside dependency

The page loads the Archivo typeface from Google Fonts and falls back to system fonts if that fails. Everything else is in this repository.
