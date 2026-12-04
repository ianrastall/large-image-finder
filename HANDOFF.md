# HANDOFF.md

## Current state

- `index.html` is complete and deployed through the stock Jekyll Pages workflow.
- Dark theme is the default, with a Light mode / Dark mode toggle remembered in `localStorage` (`lif.theme`).
- Footer carries the Ko-fi support line.

## Decisions

- Sources are Wikimedia Commons and Openverse because both allow anonymous browser requests. Google's Custom Search JSON API is closed to new customers and ends 1 January 2027; Bing's image API was retired.
- "Downloadable" means the full-size original answers a CORS request with an image (or octet-stream) content type. With "Only one-click downloads" off, a CORS-blocked image is also accepted if it loads in an `<img>`, and its real dimensions are measured from that load.
- Sort key: width times height, then bytes.
- Jekyll was kept because it was already set up. `_config.yml` excludes the Markdown docs and `LICENSE` from the published site.

## Verification done

- jsdom 24 with mocked Commons and Openverse responses: SVG skipped, duplicate URL dropped, 404 / HTML / CORS-blocked results hidden with correct reason counts, missing dimensions measured, order largest first, minimum-size filter, Load more hidden when sources are exhausted. Both settings of "Only one-click downloads" tested.
- Headless Chromium screenshots of both themes; theme choice persists across reload.
- Live API calls were NOT tested from the development environment (its network blocks both APIs). The first live search on GitHub Pages is the real test.

## Unresolved

- Unknown how many Openverse image hosts send CORS headers. If many Openverse results are hidden as "blocks direct download", that is the cause.
- Fixed in this pass: the Load more button was visible before any search because `#more{display:block}` overrode `[hidden]`.

## Next recommended action

- Run a few real searches on the live page and note the hidden-reason counts in the status line.
- Possible follow-up: a browser extension that sorts and checks actual Google Images results (discussed, not started).
