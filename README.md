# large-image-finder

An image search interface that automatically sorts by size and only presents fully downloadable images.

Live page: https://ianrastall.github.io/large-image-finder/

## What it does

- Searches these sources directly from the browser, with no backend:
  - No key: Wikimedia Commons, Openverse, Europeana (shared demo key unless you add your own), The Metropolitan Museum of Art, Cleveland Museum of Art, SMK (National Gallery of Denmark), Smithsonian Open Access (shared DEMO_KEY unless you add your own), NASA Image and Video Library, Wellcome Collection, Minneapolis Institute of Art.
  - Free key: Unsplash, Harvard Art Museums.
  - Optional keys that raise rate limits: Wikimedia (OAuth 2 client, client-credentials grant), Openverse (registered client), Europeana, Smithsonian (api.data.gov).
- Precise search:
  - The main box needs every word. Quotes make a phrase, a leading minus excludes a word, and a trailing * matches any ending. Common words such as "the" are ignored outside quotes.
  - Extra fields: exact phrase, also one of these words, none of these words, creator or artist.
  - Match words in titles only, in titles, descriptions and tags (default), or accept anything the source matched.
  - Every result is checked against the terms using the text its source returns, because the services themselves match loosely (stemming, related fields, fuzzy matches). The status line counts what was dropped.
  - Filters for minimum size, orientation, format and licence. Where a service supports a filter it is also sent with the request, so the scan is spent on likely matches. Sources that cannot match the filters (for example TIFF from a JPEG-only museum) are skipped.
- Checks every result's full-size file before showing it. Dead links and HTML pages posing as images are hidden. Openverse results whose host blocks one-click saving are also hidden while "Strict Openverse check" is on.
- Museum, library and NASA files whose server blocks one-click saving are still shown with an Open file button instead of Download.
- Sorts everything scanned so far by pixel count, then file size. Load more scans further and re-sorts.
- Download saves the original file with its real filename. Cleveland results also link the 3400 px JPEG beside the full TIFF.

## Privacy

- Nothing is stored. No search history, saved options, cookies, local storage or remembered keys; the theme choice also lasts only for the visit.
- No autocomplete or suggestions: fields turn off browser autofill, spelling and writing suggestions, and password-manager prompts, and the page resets its fields when it loads.
- Searches are never put in the page address, and search requests ask the browser not to cache them.
- Keys are held in memory while the page is open and sent only to their own service. To reuse them, "Save keys to file" writes a JSON file you keep; "Load keys from file" reads it back.

## Limits

- This is not a whole-web search. Google's image search API is closed to new customers and ends on 1 January 2027, Bing's image API was retired, and Brave's image API does not accept requests from web pages. The page uses open collections and free APIs.
- Anonymous Openverse searches stop at about 240 results per query and about one request per second; a registered client lifts both. Wikimedia allows about 200 requests a minute from a browser; a token raises that only for established editors. Smithsonian's DEMO_KEY allows about 30 requests an hour per IP; Europeana's demo key is shared. Unsplash allows 50 requests an hour on a new key.
- The Met blocks a connection for a while after bursts of requests.
- Smithsonian natural-history specimen scans are skipped; they matched place names in searches and buried real results.
- Not included: Art Institute of Chicago and Pixabay (their APIs refuse requests from web pages; Pixabay full size also needs approval), Library of Congress (search returns thumbnails only and is slow), Rijksmuseum (several requests per object), Flickr (API keys need a Pro account; Flickr's open images come through Openverse), Pexels (new API keys are paused), DPLA (links to provider pages, not files).
- Largest-first applies to the results scanned so far, because no source can sort by file size.
- Licences vary per image. Check the source page before reuse.

## Running locally

Open `index.html` in a current browser. Everything is in that one file.

## Support

If this software saved you a few hours of work, or is something you would have paid $5 for, consider throwing something my way.

[Buy me a coffee on Ko-fi](https://ko-fi.com/ianrastall)

## License

Public domain (The Unlicense). See `LICENSE`.
