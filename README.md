# Quiet Labs Policies

Static site hosting per-app pages and privacy policies for Quiet Labs Android apps, deployed to Cloudflare Workers (`quietlabs-policies.quietlabsclub.workers.dev`).

## Apps
- Quiet Shelf (`app.quietshelf`) — `/quiet-shelf/` and `/quiet-shelf/privacy`
- Lens Ledger (`app.lensledger`) — `/lens-ledger/` and `/lens-ledger/privacy`
- OnePlus Hub (`app.oneplushub`) — `/oneplus-hub/` and `/oneplus-hub/privacy`

Legacy `/privacy` and `/privacy.html` URLs redirect (301) to `/quiet-shelf/privacy` via `_redirects`.

## Beta leaderboard
`/quiet-shelf/leaderboard` shows the list in `quiet-shelf/leaderboard.csv`. Keep the first line and add one `nickname,points` per line, in any order; the page sorts them. This repo is public: put nicknames only in it, never email addresses.
