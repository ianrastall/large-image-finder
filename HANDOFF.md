# HANDOFF.md

## Current state

- `index.html` searches eight sources: Wikimedia Commons, Openverse, The Met, Cleveland Museum of Art, SMK, Smithsonian, NASA (no key), and Unsplash (free user key, off by default). Eight in all.
- Dark theme by default with a remembered light option; Ko-fi line in the footer.
- Deployed by the stock Jekyll Pages workflow; `_config.yml` keeps the docs off the site.

## Decisions

- Sources were chosen by testing each API from the live origin (see the table in `AGENTS.md`).
- "Downloadable": the full-size file answers with an image. Museum, agency and keyed sources are trusted to publish files for download, so a CORS refusal there still shows the image (after its size is read through `<img>`), with Open file instead of Download. Openverse results that refuse CORS are hidden while "Strict Openverse check" is on.
- Cleveland items point at the full TIFF (largest) and link the print JPEG; the TIFF is confirmed through its JPEG twin because browsers cannot decode TIFF.
- Direct files over 400 MB open as links rather than being buffered for Download.
- Skipped: Art Institute of Chicago (requests from the page fail), Library of Congress (thumbnails only in search, slow), Rijksmuseum (several requests per object), Flickr (keys require Pro), Pixabay (full size needs approval), Pexels (removed: new API keys paused), Europeana (needs a key; links to provider files are often broken).

## Verification done

- jsdom with mocked responses for all seven keyless sources, strict on and off: correct order, Open file for Cleveland/NASA, JPEG link for Cleveland, Met objects without public-domain images skipped, Openverse exclusions sent.
- Live API checks from https://ianrastall.github.io in the desktop app's browser for every source listed above (Unsplash checked without a key: the API answers 401 with CORS headers, image host allows CORS).

## Unresolved

- The Met blocked the test connection after the first live searches (6, then 3 object requests at a time). Now 2 at a time with 250 ms spacing; not yet confirmed live because the block was still in place.

- The Unsplash adapter has not run with a real key.
- Smithsonian DEMO_KEY is shared per IP at about 30 requests an hour.

## Next recommended action

- Add an Unsplash access key under "API keys" and run a search to confirm that adapter.
