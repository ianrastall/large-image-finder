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

- Wikimedia Commons API: `https://commons.wikimedia.org/w/api.php` with `origin=*` (CORS), generator search in namespace 6, `filetype:bitmap`.
- Openverse API: `https://api.openverse.org/v1/images/`, anonymous. Page size 20, roughly 240 results deep, about 1 request per second. `excluded_source=wikimedia` is sent when Commons is also enabled, to avoid duplicates.
- Image hosts are probed with a CORS `HEAD` (falling back to `GET` with the body aborted). A CORS failure is reported as "blocks direct download".
- No telemetry, no keys, no other network calls. Do not add any without approval.

## Code conventions

- Remote data is text, never markup: build cards with `textContent`; do not use `innerHTML` with API values.
- Every search has its own state object; async work checks `alive(st)` and drops stale results.
- Verification runs through a queue limited to 6 concurrent probes.
- Browser storage keys: `lif.settings` (search options) and `lif.theme` (only set when the light theme is chosen). All storage access is wrapped in try/catch.
- Theme: dark is the default (`data-theme="dark"` on `<html>`); `light-dark()` colours resolve from `color-scheme`.
- Keep the Ko-fi support line in the footer.
- Markdown: plain headings, no emoji or decorative symbols.
