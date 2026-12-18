# List Discogs marketplace Good Deals

Automatically list Discogs marketplace Good Deals on discogs.com. List the items of the Discogs marketplace that Discogs marks as Good Deals (its Good Deals filter), newest listings first, optionally kept to a search text or one format such as Vinyl or CD. Returns one page of 25: id, URL, release title, artists, the price in the seller's currency, shipping price to the browser's country, media and sleeve condition, seller with feedback rating, where it ships from, format, labels, release, notes and pictures, with the total count and the deals places found (tabs). Discogs shows no price before a discount on these cards, so list_price is null. Pass next_cursor back as cursor for the next page. Run it from the United States: Discogs leaves its pages empty for some browsers. When Discogs refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: discogs.com
- Address: `reduck/discogs.com/list_deals`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/discogs.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/discogs.com/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs: good-deals (the only one). Omit for it.
- `query` (string, optional): Free text to keep the deals of: artist, title, label, catalog number. Omit for all deals.
- `cursor` (string, optional): next_cursor of the previous page. Omit for the first page (25 deals).
- `format` (string, optional): Format to keep, as Discogs names it: Vinyl, CD, Cassette, Box Set...

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `query` (string | null, optional)
- `next_cursor` (string | null, optional): Pass it back as cursor for the next page. Null on the last page.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Discogs marketplace Good Deals" do?

List the items of the Discogs marketplace that Discogs marks as Good Deals (its Good Deals filter), newest listings first, optionally kept to a search text or one format such as Vinyl or CD. Returns one page of 25: id, URL, release title, artists, the price in the seller's currency, shipping price to the browser's country, media and sleeve condition, seller with feedback rating, where it ships from, format, labels, release, notes and pictures, with the total count and the deals places found (tabs). Discogs shows no price before a discount on these cards, so list_price is null. Pass next_cursor back as cursor for the next page. Run it from the United States: Discogs leaves its pages empty for some browsers. When Discogs refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Discogs marketplace Good Deals on discogs.com?

Ask an AI agent connected to Reduck to run reduck/discogs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discogs.com/list_deals

### Is there a discogs.com API to list Discogs marketplace Good Deals?

You do not need one. "List Discogs marketplace Good Deals" drives the real discogs.com pages in a browser, so it works whether or not discogs.com offers an API for this.

### What information do I need to provide?

Optional: tab, query, cursor, format.

### What does it return?

It returns tab, url, tabs, deals, query, next_cursor, has_next_page, total_results.

### Do I need to be logged in to discogs.com?

No. It only uses pages of discogs.com that are reachable without signing in.

### Does it change anything on discogs.com, or only read data?

It only reads. It looks things up on discogs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/discogs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discogs.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/discogs.com/list_deals
