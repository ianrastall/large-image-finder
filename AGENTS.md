# AGENTS.md

## Project

- Name: Large Image Finder (`large-image-finder`)
- Purpose: image search page that shows only images whose full-size file can be fetched, sorted largest first.
- Type: single-file static web page, published with GitHub Pages.
- Language: HTML, CSS and plain JavaScript in `index.html`. No framework, no build step, no runtime dependencies.
- Supported platforms: current Chromium browsers (Edge, Chrome) and Firefox, desktop and mobile.

## Layout

- `index.html`: the whole application (markup, styles, script).
- `_config.yml`: Jekyll settings; only keeps the docs out of the published site.
- `.github/workflows/jekyll-gh-pages.yml`: GitHub's stock Jekyll Pages workflow. Deploys on every push to `main`.
- `README.md`, `AGENTS.md`, `HANDOFF.md`, `LICENSE`: documentation, not published to the site.
- `.gitignore`: GitHub's Visual Studio template; nothing in it applies to this project yet.

## Commands

- Build: none. Jekyll copies `index.html` unchanged because it has no front matter.
- Run: open `index.html` in a browser, or visit https://ianrastall.github.io/large-image-finder/
- Deploy: push to `main`; check the Actions tab for the "Deploy Jekyll with GitHub Pages dependencies preinstalled" run.
- Test: no committed test suite. Earlier verification used jsdom with mocked API responses (see `HANDOFF.md`).

## External services

Each source is an entry in `SOURCES` with a batch function `(st, ss, want)`. Results tested from the live origin on 2026-12-04:

| Source | Endpoint | Files allow CORS | Notes |
|---|---|---|---|
| Wikimedia Commons | `commons.wikimedia.org/w/api.php`, `origin=*` | yes | generator search, namespace 6, `filetype:bitmap` |
| Openverse | `api.openverse.org/v1/images/` | varies | anonymous: page size 20, about 240 deep, about 1 request/second |
| The Met | `collectionapi.metmuseum.org/public/collection/v1.1/search` then `v1/objects/{id}` | yes | v1 search returns 410 since 2026-10-01; no dimensions, measured; blocks a connection for a while after bursts, so 2 object requests at a time with 250 ms spacing and one search retry |
| Cleveland | `openaccess-api.clevelandart.org/api/artworks/` | no | `full` TIFF plus `print` JPEG with sizes |
| SMK | `api.smk.dk/api/v1/art/search/` | yes | `image_native` download URL with sizes |
| Smithsonian | `api.si.edu/openaccess/api/v1.0/search`, `api_key` | yes (no content-type on HEAD) | DEMO_KEY default; resource sizes match the files; natural-history (`NMNH*`) specimen units skipped |
| NASA | `images-api.nasa.gov/search` | no | canonical `~orig` link with sizes |
| Pexels | `api.pexels.com/v1/search`, `Authorization: key` | yes | user key |
| Unsplash | `api.unsplash.com/search/photos`, `Client-ID` | yes | user key; `download_location` is pinged on download (API guideline) |

- When a direct source is enabled, its Openverse copies are excluded with `excluded_source` (names from `/v1/images/stats/`).
- Image hosts are probed with a CORS `HEAD` (falling back to `GET` with the body aborted). Results from museum, agency and keyed sources are `trusted`: when their host blocks CORS they are confirmed by reading the image size through an `<img>` (`peekSize`, which stops the transfer once the size is known) and shown with an Open file link. Untrusted (Openverse) results that block CORS are hidden while the strict check is on.
- No telemetry, no keys, no other network calls. Do not add any without approval.

## Code conventions

- Remote data is text, never markup: build cards with `textContent`; do not use `innerHTML` with API values.
- Every search has its own state object; async work checks `alive(st)` and drops stale results.
- Verification runs through a queue limited to 6 concurrent probes.
- Browser storage keys: `lif.settings` (sources and search options; the first version's `c`/`o` fields are migrated), `lif.keys` (user API keys) and `lif.theme` (only set when the light theme is chosen). All storage access is wrapped in try/catch.
- API keys are never committed; they come only from the user's own inputs.
- Theme: dark is the default (`data-theme="dark"` on `<html>`); `light-dark()` colours resolve from `color-scheme`.
- Keep the Ko-fi support line in the footer.
- Markdown: plain headings, no emoji or decorative symbols.
