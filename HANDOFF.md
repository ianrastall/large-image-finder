# HANDOFF.md

## Current state

- `index.html` searches twelve sources: Wikimedia Commons, Openverse, Europeana, The Met, Cleveland Museum of Art, SMK, Smithsonian, NASA, Wellcome Collection and Minneapolis Institute of Art with no key, plus Unsplash and Harvard Art Museums with a free key (off until a key is entered).
- Precise search (2026-12-08): all-words box with quoted phrases, `-exclusions` and `*` endings; exact phrase, any-of, none-of and creator fields; match in titles only, titles and descriptions (default) or anything. Each result is checked in the page against its source's own text, and the status line counts what was dropped.
- Filters: minimum size, orientation, format, licence category. Sent to sources that support them, applied in the page to all.
- Optional keys raise limits: Wikimedia and Openverse client credentials (exchanged for short-lived tokens in memory), Europeana, Smithsonian.
- No saved state, no autocomplete or suggestions. Keys can be saved to and loaded from a file the user keeps.
- Dark theme by default; Ko-fi line in the footer.
- Deployed by the stock Jekyll Pages workflow; `_config.yml` keeps the docs off the site.

## Decisions

- Sources were chosen by testing each API from the live origin (see the table in `AGENTS.md`).
- The services match loosely (stemming, related fields, fuzzy search), which made results "pull in everything". Server-side field queries narrow the scan; the in-page check makes the terms binding.
- Common words are ignored outside quotes so that "lighthouse at night" does not require "at" in titles.
- Changing a filter or source re-runs the search, because most filters are also sent to the services.
- Wikimedia: browser requests are limited to about 200 a minute in 2026; authenticated requests from established editors get 2000. Owner-only OAuth 2 tokens are treated as anonymous for rate limiting, so the page uses the client-credentials grant.
- "Downloadable": the full-size file answers with an image. Trusted sources whose host refuses CORS still show the image (after its size is read through `<img>`), with Open file instead of Download. Openverse results that refuse CORS are hidden while "Strict Openverse check" is on.
- Cleveland items point at the full TIFF (largest) and link the print JPEG; with the JPEG format filter the print JPEG is used.
- Direct files over 400 MB open as links rather than being buffered for Download.
- Rendering uses `requestAnimationFrame` with a 250 ms timer fallback, so the grid and status still update in a background tab.
- Skipped: Art Institute of Chicago, Pixabay and Brave Search (requests from the page fail), Library of Congress (thumbnails only in search, slow), Rijksmuseum (several requests per object), Flickr (keys require Pro), Pexels (new API keys paused), DPLA (provider links, not files), Bing (retired), Google (closed to new customers).

## Verification done

- 2026-12-08, Chromium in the desktop app's browser pane, page served from localhost: "lighthouse night" (265 shown, 73 dropped for not matching); title-only "lighthouse -museum" with public domain, landscape and 4 MP (every shown result had "lighthouse" in its title, no "museum", landscape, at least 4 MP, PD/CC0 licence); "sunflowers" with creator "van gogh" (only Van Gogh); phrase "saturn rings" with TIFF (JPEG-only sources skipped and listed); stopword-only query rejected; Unsplash switches on when its key is entered; Clear keys empties the fields; local and session storage stay empty.
- CORS and parameter checks from https://ianrastall.github.io for every new endpoint, the Openverse and Wikimedia token endpoints, and Wikimedia `crossorigin` with a bearer header.
- Earlier (2026-12-04): jsdom with mocked responses for the original seven keyless sources, and live checks of each from the published page.

## Unresolved

- Not run with real keys: Wikimedia and Openverse client credentials, a personal Europeana key, Unsplash, Harvard.
- The Met refused requests from the test connection again on 2026-12-08 after a few searches.
- Smithsonian DEMO_KEY is shared per IP at about 30 requests an hour; Europeana's `api2demo` is shared by everyone.

## Next recommended action

- Register an Openverse client and a Wikimedia OAuth 2 client (client credentials), save them with "Save keys to file", and run a search to confirm the token paths.
