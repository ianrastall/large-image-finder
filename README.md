# large-image-finder

An image search interface that automatically sorts by size and only presents fully downloadable images.

Live page: https://ianrastall.github.io/large-image-finder/

## What it does

- Searches Wikimedia Commons and Openverse (openly licensed images) directly from the browser. No API keys, no backend.
- Checks every result's full-size original before showing it. Dead links, HTML pages posing as images, and (by default) hosts that block direct saving are hidden, with a count of each reason in the status line.
- Sorts everything scanned so far by pixel count, then file size. Load more scans further and re-sorts.
- Download saves the original file with its real filename. Original and Source page links open the file and its licence page.
- Minimum size filter (1 to 50 MP), results-per-source control, and an "Only one-click downloads" switch. Turning that off also shows images that load but whose host blocks direct saving; those are saved from the Original link.
- Dark theme by default; a light theme choice is remembered per browser.

## Limits

- This is not a whole-web search. Google's image search API is closed to new customers and ends on 1 January 2027, so the page uses the two open collections above.
- Openverse limits anonymous searches to roughly the first 240 results per query and about one request per second.
- Largest-first applies to the results scanned so far, because neither source can sort by file size.
- Licences vary per image. Check the source page before reuse.

## Running locally

Open `index.html` in a current browser. Everything is in that one file.

## Support

If this software saved you a few hours of work, or is something you would have paid $5 for, consider throwing something my way.

[Buy me a coffee on Ko-fi](https://ko-fi.com/ianrastall)

## License

Public domain (The Unlicense). See `LICENSE`.
