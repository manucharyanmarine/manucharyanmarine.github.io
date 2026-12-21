# HarMar Games website (GitHub Pages)

This folder is a clone of the GitHub repository `manucharyanmarine/manucharyanmarine.github.io`: what is pushed to
`main` is what the site serves. It is shared by all the games (LampBloom, Last Tile, later Gizmo Yard); it used to live
in `LampBloom/Website` (moved 2026-12-21). `README.md` and `_config.yml` are not published (`_config.yml` excludes
the README).

Files for the free studio site at **https://manucharyanmarine.github.io**, needed for Google Play (developer
website, privacy policy URL) and for ad networks (`app-ads.txt` at the site root). The game opens
its privacy policy from Settings and the consent card (LampBloom `Menus.PrivacyUrl`, Last Tile `GameManager.PrivacyUrl`).
Each game has its own folder; the site root keeps only what belongs to the whole site.

| File | What it is |
|---|---|
| `index.html` | Studio page, one card per game (developer website for Play Console) |
| `lampbloom/privacy.html` | LampBloom's privacy policy (EN, with HY and RU summaries). Must match what the game does |
| `lampbloom/terms.html` | LampBloom's Terms of Service (EN, with HY and RU summaries). Play Console asks for its link for each app, because the account is declared as a **trader** |
| `app-ads.txt` | Authorised ad sellers (LevelPlay / ironSource). Must sit at the site root |
| `404.html` | Page shown by GitHub Pages for a wrong address |
| `favicon.png` | Site icon (made from LampBloom's icon) |
| `lampbloom/icon-192.png` | LampBloom's icon for its card |
| `lampbloom/icon.png` | LampBloom's full-size icon (1024 px), a copy of `LampBloom/Assets/Branding/AppIcon.png` |
| `lasttile/icon-192.png` | Last Tile's icon for its card (from `LastTile/Assets/Branding/AppIcon.png`) |
| `lasttile/privacy.html` | Last Tile's privacy policy (the game opens this URL); the only copy, edit it here |
| `lasttile/terms.html` | Last Tile's Terms of Service (EN, with HY and RU summaries), for Play Console like LampBloom's; adds online play and fair-play rules |
| `privacy.html`, `terms.html` | **Redirects** to `lampbloom/…` (keeping `#anchor`), since 2026-12-21. LampBloom 1.0.x opens `/privacy.html` and Play Console may still point to the old addresses: never delete them |

The pages load nothing from other sites (no fonts, scripts or trackers) and carry a strict Content-Security-Policy.

## Keep in step with the game

- **Privacy policies.** Change the game's policy (`lampbloom/privacy.html` for LampBloom, `lasttile/privacy.html` for Last
  Tile) and its effective date whenever the game changes what it collects or
  shares: ad SDK or networks, consent, analytics/diagnostics, backup, permissions. Then commit and push.
- **app-ads.txt.** The `ironsrc.com` line and the resellers come from the LevelPlay dashboard. When a mediated
  network is switched on there (for example Unity Ads), add the line the dashboard shows for it. Never invent lines.
- **Google Play link.** When a game is in production on Google Play, replace its "coming soon to Google Play" badge in
  `index.html` with a link to the store page (a closed-test page is not public).

## Check locally before pushing

Open `index.html`, the game pages and `404.html` straight from this folder in a browser: no network is needed.

## Publish

GitHub Pages serves the `main` branch, root folder (Settings → Pages → Deploy from a branch).

1. Commit the change here, then `git push` (sign-in to GitHub once on this computer, through Git Credential Manager).
2. After a minute open the changed pages, for example https://manucharyanmarine.github.io/lampbloom/privacy.html,
   https://manucharyanmarine.github.io/lasttile/privacy.html and https://manucharyanmarine.github.io/app-ads.txt,
   and check that they show the new text.
