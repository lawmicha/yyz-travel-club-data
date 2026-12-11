# YYZ Travel Club — deals data

Public deals data for [YYZ Travel Club](https://yyztravelclub.com).

- `deals.json` is the live source of truth for deals on the site (18 deals as of Dec 11, 2026).
- The site code lives in the private repo `lawmicha/yyz-travel-club` and fetches this file at runtime from `https://raw.githubusercontent.com/lawmicha/yyz-travel-club-data/main/deals.json`.
- To update deals: edit `deals.json`, commit, push to `main`. No site redeploy is needed; visitors pick up the new file within ~10 minutes (cache-buster).
- No secrets in this repo — deals data only.
