# large-image-finder

An image search interface that automatically sorts by size and only presents fully downloadable images.

Live page: https://ianrastall.github.io/large-image-finder/

## What it does

- Searches these sources directly from the browser, with no backend:
  - No key: Wikimedia Commons, Openverse, The Metropolitan Museum of Art, Cleveland Museum of Art, SMK (National Gallery of Denmark), Smithsonian Open Access (shared DEMO_KEY unless you add your own), NASA Image and Video Library.
  - Free key, entered under "API keys" and kept only in your browser: Unsplash.
- Checks every result's full-size file before showing it. Dead links and HTML pages posing as images are hidden, with a count of each reason in the status line. Openverse results whose host blocks one-click saving are also hidden while "Strict Openverse check" is on.
- Museum and NASA files whose server blocks one-click saving are still shown (the institution publishes them for download) with an Open file button instead of Download.
- Sorts everything scanned so far by pixel count, then file size. Load more scans further and re-sorts.
- Download saves the original file with its real filename. Cleveland results also link the 3400 px JPEG beside the full TIFF.
- Minimum size filter (1 to 50 MP), results-per-source control, and per-source on/off switches.
- Dark theme by default; a light theme choice is remembered per browser.

## Limits

- This is not a whole-web search. Google's image search API is closed to new customers and ends on 1 January 2027, so the page uses open collections and free APIs.
- Openverse limits anonymous searches to roughly the first 240 results per query and about one request per second. Smithsonian's DEMO_KEY allows about 30 requests an hour per IP; Unsplash allows 50 an hour on a new key.
- Smithsonian natural-history specimen scans are skipped; they matched place names in searches and buried real results.
- Not included: Art Institute of Chicago (its API refused requests from this page), Library of Congress (search returns thumbnails only and is slow), Rijksmuseum (several requests per object), Flickr (API keys now need a Pro account), Pixabay (full size needs approval), Pexels (new API keys are paused).
- Largest-first applies to the results scanned so far, because neither source can sort by file size.
- Licences vary per image. Check the source page before reuse.

## Running locally

Open `index.html` in a current browser. Everything is in that one file.

## Support

If this software saved you a few hours of work, or is something you would have paid $5 for, consider throwing something my way.

[Buy me a coffee on Ko-fi](https://ko-fi.com/ianrastall)

## License

Public domain (The Unlicense). See `LICENSE`.
