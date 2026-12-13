# Sudoku

A mobile-first Sudoku. No ads, no tracking, no third-party requests. Installs to the home screen and works offline.

Difficulty is set by the hardest solving technique a puzzle needs, not by clue count:

| Level  | Hardest technique needed |
|--------|--------------------------|
| Easy   | Naked and hidden singles |
| Medium | Locked candidates, naked/hidden pairs |
| Hard   | Triples, X-Wing, Y-Wing |
| Expert | Swordfish, XYZ-Wing, quads, alternating inference chains |

Every puzzle has exactly one solution and can be solved without guessing.

## Files

- `index.html` – the whole game (UI, puzzle generator, technique grader)
- `sw.js` – service worker for offline play; bump `VERSION` on every release
- `manifest.webmanifest`, `icons/` – install metadata and home-screen icons
- `fonts/outfit.woff2` – self-hosted Outfit (SIL Open Font License), so no Google Fonts request

No build step. Any static host works.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Push this repo to GitHub.
2. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. It is live at `https://<user>.github.io/<repo>/` within a minute or two.

## Custom domain

1. Add a file `CNAME` at the repo root containing just the domain, e.g. `sudoku.example.com`.
2. At your DNS provider:
   - Subdomain (`sudoku.example.com`): `CNAME` record → `<user>.github.io`
   - Apex domain (`example.com`): `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     (and optionally `AAAA` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`)
3. Repo → Settings → Pages → Custom domain: enter the domain, wait for the DNS check, then tick "Enforce HTTPS".
4. Recommended: verify the domain under your GitHub account settings → Pages, so nobody else can claim it.

## Releasing an update

Edit, bump `VERSION` in `sw.js`, commit, push. Installed copies pick up the new page on their next online launch.
