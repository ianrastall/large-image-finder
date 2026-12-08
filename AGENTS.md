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
- Test: no committed test suite. Serve the folder (for example `python -m http.server`) and search in a browser; see `HANDOFF.md` for what was checked.

## External services

Each source is an entry in `SOURCES` with a batch function `(st, ss, want)`. `fmts` lists the formats a source can return and `lic` the most open licence category it offers; a source that cannot satisfy the filters is skipped. `ov` and `eu` name the source inside Openverse and Europeana so those copies are excluded. Results tested from the live origin on 2026-12-04 and 2026-12-08:

| Source | Endpoint | Files allow CORS | Notes |
|---|---|---|---|
| Wikimedia Commons | `commons.wikimedia.org/w/api.php`, `origin=*` | yes | CirrusSearch: `intitle:`, quoted phrases, `-term`, `filemime:`, `filew:>`/`fileh:>`; imageinfo with thumbnails is capped at 50 per request. With a token: `crossorigin=` plus `Authorization: Bearer`, token from `meta.wikimedia.org/w/rest.php/oauth2/access_token` (client credentials) |
| Openverse | `api.openverse.org/v1/images/` | varies | `q` (phrases, `-term`) or `title`; `license`, `license_type`, `extension`, `aspect_ratio`. Anonymous: page size 20, about 240 deep, about 1 request/second. Token from `/v1/auth_tokens/token/` (client credentials) |
| Europeana | `api.europeana.eu/record/v2/search.json`, `wskey` | varies | Solr query (`title:`, `who:`, `NOT DATA_PROVIDER:`); `qf` for `TYPE`, `IMAGE_SIZE`, `IMAGE_ASPECTRATIO`, `MIME_TYPE` (repeated `qf` on one field is OR); `reusability=open`; cursor paging. `api2demo` is the default key. Full file is `edmIsShownBy`, size measured |
| The Met | `collectionapi.metmuseum.org/public/collection/v1.1/search` then `v1/objects/{id}` | yes | `title=true` limits to titles; no dimensions, measured; blocks a connection for a while after bursts, so 2 object requests at a time with 250 ms spacing and one search retry |
| Cleveland | `openaccess-api.clevelandart.org/api/artworks/` | no | `q` or `title`, `artists`; `full` TIFF plus `print` JPEG with sizes |
| SMK | `api.smk.dk/api/v1/art/search/` | yes | `image_native` download URL with sizes |
| Smithsonian | `api.si.edu/openaccess/api/v1.0/search`, `api_key` | yes (no content-type on HEAD) | DEMO_KEY default; boolean query with `AND NOT`; natural-history (`NMNH*`) specimen units skipped |
| NASA | `images-api.nasa.gov/search` | no | `q` or `title`; canonical `~orig` link with sizes |
| Wellcome Collection | `api.wellcomecollection.org/catalogue/v2/images` | yes | `locations.license` filter; IIIF `.../full/full/0/default.jpg`; `aspectRatio` in results, size measured |
| Minneapolis Institute of Art | `search.artsmia.org/{query}` | no | Elasticsearch query string in the path (`title:`, `artist:`, `rights_type:"Public Domain"`); full file `https://{id % 7}.api.artsmia.org/full/{id}.jpg`, sizes in the record |
| Unsplash | `api.unsplash.com/search/photos`, `Client-ID` | yes | user key; `orientation`; `download_location` is pinged on download (API guideline) |
| Harvard Art Museums | `api.harvardartmuseums.org/object`, `apikey` | not checked | user key; API answers with CORS headers; images with `imagepermissionlevel` 0, IIIF full size, measured. Not yet run with a real key |

- Server-side queries narrow the scan, but the services match loosely, so every result is also checked in the page (`matches`) against the titles, descriptions, tags and creators the source returned. Words match whole, ignoring case and accents, with an optional plural ending; `*` matches any ending.
- Image hosts are probed with a CORS `HEAD` (falling back to `GET` with the body aborted). Results from museum, library, agency and keyed sources are `trusted`: when their host blocks CORS they are confirmed by reading the image size through an `<img>` (`peekSize`, which stops the transfer once the size is known) and shown with an Open file link. Untrusted (Openverse) results that block CORS are hidden while the strict check is on.
- No telemetry and no network calls other than the sources and their token endpoints. Do not add any without approval.

## Code conventions

- Remote data is text, never markup: build cards with `textContent`; do not use `innerHTML` with API values.
- Every search has its own state object; async work checks `alive(st)` and drops stale results.
- Verification runs through a queue limited to 6 concurrent probes.
- No saved state: no localStorage, sessionStorage, cookies, IndexedDB or URL changes. Searches, options, keys and the theme last only while the page is open. Fields are reset on load.
- No autocomplete or suggestions: every text field has `autocomplete=off`, no `name`, spellcheck, autocorrect and writing suggestions off, and password-manager ignore attributes. Keep it that way for new fields.
- JSON requests use `cache: 'no-store'` so search URLs do not sit in the HTTP cache.
- Keys reach the page only from its inputs or from a keys file the user loads; "Save keys to file" writes that file. OAuth tokens are kept in memory only.
- API keys are never committed.
- Theme: dark is the default (`data-theme="dark"` on `<html>`); the toggle is not remembered. `light-dark()` colours resolve from `color-scheme`.
- Keep the Ko-fi support line in the footer.
- Markdown: plain headings, no emoji or decorative symbols.
