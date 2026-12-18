# Search Discogs marketplace items

Automatically search Discogs marketplace items on discogs.com. Search the Discogs marketplace (records, CDs, cassettes for sale by its sellers) by free text, optionally kept to one format such as Vinyl or CD, newest listings first. Returns one page of 25 items: id, URL, release title, artists, the price in the seller's currency, shipping price to the browser's country, media and sleeve condition, seller with feedback rating, where it ships from, deal mark, format, labels, release, notes and pictures, with the total count. Pass next_cursor back as cursor for the next page. Run it from the United States: Discogs leaves its pages empty for some browsers. When Discogs refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: discogs.com
- Address: `reduck/discogs.com/search-products`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/discogs.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/discogs.com/search-products
```

## Input

- `query` (string, required): Free-text search: artist, title, label, catalog number.
- `cursor` (string, optional): next_cursor of the previous page. Omit for the first page (25 items).
- `format` (string, optional): Format to keep, as Discogs names it: Vinyl, CD, Cassette, Box Set, DVD...

## Output

- `url` (string, required)
- `items` (array, required)
- `has_next_page` (boolean, required)
- `query` (string | null, optional)
- `next_cursor` (string | null, optional): Pass it back as cursor for the next page. Null on the last page.
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Discogs marketplace items" do?

Search the Discogs marketplace (records, CDs, cassettes for sale by its sellers) by free text, optionally kept to one format such as Vinyl or CD, newest listings first. Returns one page of 25 items: id, URL, release title, artists, the price in the seller's currency, shipping price to the browser's country, media and sleeve condition, seller with feedback rating, where it ships from, deal mark, format, labels, release, notes and pictures, with the total count. Pass next_cursor back as cursor for the next page. Run it from the United States: Discogs leaves its pages empty for some browsers. When Discogs refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Discogs marketplace items on discogs.com?

Ask an AI agent connected to Reduck to run reduck/discogs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discogs.com/search-products

### Is there a discogs.com API to search Discogs marketplace items?

You do not need one. "Search Discogs marketplace items" drives the real discogs.com pages in a browser, so it works whether or not discogs.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: cursor, format.

### What does it return?

It returns url, items, query, next_cursor, has_next_page, total_results.

### Do I need to be logged in to discogs.com?

No. It only uses pages of discogs.com that are reachable without signing in.

### Does it change anything on discogs.com, or only read data?

It only reads. It looks things up on discogs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/discogs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discogs.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/discogs.com/search-products
