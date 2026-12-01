# Scope of Physics

A single-file, self-contained visual deck on the scope of physics built with plain
HTML, CSS and SVG — twelve branches and six fields, 25 slides — served behind a
password gate from a Cloudflare Worker.

Live: <https://project.class9hub.com>

## How it fits together

| Path | What it is |
| --- | --- |
| `public/index.html` | The whole deck: markup, styles, script and drawn visuals in one file (~48 KB). |
| `public/img/` | 28 WebP stills, one per slide plus three portraits, 1.2 MB in total. |
| `public/audio/` | 24 short MP3 clips for heading narration; the Questions page is deliberately silent. |
| `public/404.html` | Styled not-found page. |
| `public/_headers` | `no-store` plus standard hardening headers for every asset. |
| `public/robots.txt` | Keeps the private deck out of search engines. |
| `src/worker.js` | The gate. Checks the password, pulls every asset into memory, hands the deck back, and only serves assets carrying the short-lived token. |
| `wrangler.jsonc` | Worker + static-assets binding, route `project.class9hub.com`. |

## The gate

1. `GET /` returns the password page; nothing about the deck is sent.
2. `POST /__unlock` compares the password in constant time, then streams the HTML
   plus every image and audio file into the page as blobs. A progress bar covers the
   transfer, which is why the deck opens all at once instead of slide by slide.
3. Asset URLs only resolve when they carry the `?k=` token derived from
   `SESSION_SECRET`, so a direct link to `/img/…` returns 404.
4. Nothing is written to the device: no cookies, no storage, no service worker.

## Required configuration

Two Worker secrets must be set, otherwise the gate answers `500 Gate is not configured yet.`:

```sh
wrangler secret put PASSWORD
wrangler secret put SESSION_SECRET   # any long random string
```

## Deploy

```sh
npm install -g wrangler      # once
wrangler login               # once
wrangler deploy
```

Wrangler uploads `public/` as static assets and publishes `src/worker.js` to the
`project.class9hub.com` custom domain.

## Notes

- The deck has no dependencies, no build step and no external requests — open
  `public/index.html` directly to work on it locally.
- Keyboard: arrows / space move between slides, `P` (or `M`) toggles narration.
- On the Questions page, click a question (or Tab to it and press Enter) to show its answer at the foot of the page; click it again to close.
- Since the page is `no-store`, a redeploy is picked up on the next reload.
