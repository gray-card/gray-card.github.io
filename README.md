# gray-card.github.io

The landing page for **[Gray Card](https://graycard.app)**, a pure-Rust, scene-referred RAW photo
editor for film and digital.

This repository is the [gray-card](https://github.com/gray-card) organization's
user/organization GitHub Pages site. It owns the apex domain **`graycard.app`** (via the `CNAME`
file here) and serves the static landing page at the site root. Sibling apps such as
[Hypo](https://hypo.graycard.app/) (`gray-card/hypo`) use their own project Pages custom
domain (`hypo.graycard.app`); see that repo for DNS details. A redirect at `/hypo/`
forwards old bookmarks to the subdomain.

## What's here

- `index.html`: the whole page (self-contained; inline CSS, no build step).
- `fonts/`: self-hosted Space Grotesk and JetBrains Mono variable woff2 (no external font requests).
- `favicon.svg`, `apple-touch-icon.png`, `og.svg`, `og.png`: the shared graycard/hypo mark and the
  social card. The mark's centre dot is the product colour: blue for Gray Card, amber for hypo.
- `CNAME`: `graycard.app`.
- `.github/workflows/deploy.yml`: deploys to GitHub Pages on push to `main`.

## Local preview

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

Any push to `main` runs the Pages workflow (`configure-pages` → `upload-pages-artifact` →
`deploy-pages`) and publishes the site. No local build is required.

## DNS

The apex `graycard.app` points at GitHub Pages:

- `A` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `AAAA` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
- optional `www` → `CNAME gray-card.github.io.`
- `hypo` → `CNAME gray-card.github.io.` (Hypo's project Pages custom domain)

Then set the custom domain to `graycard.app` under **Settings → Pages** on this repo and
enable **Enforce HTTPS**. Configure `hypo.graycard.app` on the hypo repo's Pages settings.

## Licence

Site content © Aaron Steven White. Gray Card is GPL-3.0-or-later.
