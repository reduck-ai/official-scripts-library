# List Albertsons deals

Automatically list Albertsons deals on albertsons.com. List the deals of Albertsons.com at the store that serves a US ZIP code, 30 a page: the products of its Sale Prices page, or of its Buy One Get One Free page. Returns each product's id, link, name, price in US dollars, list_price (the crossed-out price before the discount), coupon, the promotion in the site's words with its end date, unit price, rating, review count, picture and badges. tabs gives the two deals pages: pass the id of one as tab to read it; without it, the script reads Sale Prices. On Buy One Get One Free, price is for one item and coupon says how many to add. filters gives the departments and brands of the page: pass their values back as filters. Pass next_cursor back as cursor for the next page; it is null on the last one. A ZIP code that only sister stores (Safeway, Vons…) serve is refused, with their names.

- Site: albertsons.com
- Address: `reduck/albertsons.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/albertsons.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/albertsons.com/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id from tabs.
- `sort` (string, optional): The site's sort orders: Best Match, Price low to high, Most Popular.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `filters` (array, optional): Filters of the page, each as the value given in filters of an earlier call, e.g. "departmentName:Beverages".
- `zipCode` (string, optional): US ZIP code to deliver to, e.g. "89123": the deals are those of the Albertsons store that serves it. Default 83713 (Boise, Idaho), the site's own.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required)
- `ships_to` (string, required): The place in the site's header.
- `next_cursor` (integer | null, required): Null on the last page.
- `total_results` (integer, required)

## FAQ

### What does "List Albertsons deals" do?

List the deals of Albertsons.com at the store that serves a US ZIP code, 30 a page: the products of its Sale Prices page, or of its Buy One Get One Free page. Returns each product's id, link, name, price in US dollars, list_price (the crossed-out price before the discount), coupon, the promotion in the site's words with its end date, unit price, rating, review count, picture and badges. tabs gives the two deals pages: pass the id of one as tab to read it; without it, the script reads Sale Prices. On Buy One Get One Free, price is for one item and coupon says how many to add. filters gives the departments and brands of the page: pass their values back as filters. Pass next_cursor back as cursor for the next page; it is null on the last one. A ZIP code that only sister stores (Safeway, Vons…) serve is refused, with their names.

### How do I automatically list Albertsons deals on albertsons.com?

Ask an AI agent connected to Reduck to run reduck/albertsons.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/albertsons.com/list_deals

### Is there a albertsons.com API to list Albertsons deals?

You do not need one. "List Albertsons deals" drives the real albertsons.com pages in a browser, so it works whether or not albertsons.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters, zipCode.

### What does it return?

It returns tab, url, tabs, deals, filters, ships_to, next_cursor, total_results.

### Do I need to be logged in to albertsons.com?

No. It only uses pages of albertsons.com that are reachable without signing in.

### Does it change anything on albertsons.com, or only read data?

It only reads. It looks things up on albertsons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/albertsons.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/albertsons.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/albertsons.com/list_deals
