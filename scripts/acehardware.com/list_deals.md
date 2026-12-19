# List Ace Hardware deals

Automatically list Ace Hardware deals on acehardware.com. List the products of acehardware.com's Sales & Specials pages, 30 a page: by default the page its Deals menu opens (Top Sales and Specials), or another sales page by the id from tabs. Each deal gives its item number, name, URL, brand, price and the struck-through price before the discount, currency, images, rating and review count, badges such as Sale or Clearance, the card's promotion line, and its pickup and shipping lines for the store the site picks from the browser's location. Takes the sort orders and the filters of the page (category, brand, price, special offers such as Sale, Clearance or Buy & Get, rating), whose values come back in filters. Returns tabs (the sales pages of the site, with their ids), total_results and has_next_page. A sales page with no product returns an empty list. When Ace Hardware refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: acehardware.com
- Address: `reduck/acehardware.com/list_deals`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acehardware.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acehardware.com/list_deals
```

## Input

- `tab` (string, optional): A sales page, by its id from tabs (for example 16878 for Shop All Sales and Specials). Omit for the page the site's Deals menu opens.
- `page` (integer, optional): Result page, 30 deals a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: price asc (Price: Low to High), price desc, productName asc (A-Z), productName desc, createDate desc (most recent first), createDate asc. Omit for the site's default (Recommended).
- `filters` (array, optional): Filters of the page, each as the value field of filters in an earlier result, e.g. "tenant~promotional-code:clearance" (Clearance), "tenant~brand-name-attribute:milwaukee", "price:[25 TO 50]".

## Output

- `tab` (string | null, required): The id of the sales page read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `page` (integer, optional)
- `store` (string | null, optional)
- `tab_name` (string | null, optional)

## FAQ

### What does "List Ace Hardware deals" do?

List the products of acehardware.com's Sales & Specials pages, 30 a page: by default the page its Deals menu opens (Top Sales and Specials), or another sales page by the id from tabs. Each deal gives its item number, name, URL, brand, price and the struck-through price before the discount, currency, images, rating and review count, badges such as Sale or Clearance, the card's promotion line, and its pickup and shipping lines for the store the site picks from the browser's location. Takes the sort orders and the filters of the page (category, brand, price, special offers such as Sale, Clearance or Buy & Get, rating), whose values come back in filters. Returns tabs (the sales pages of the site, with their ids), total_results and has_next_page. A sales page with no product returns an empty list. When Ace Hardware refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Ace Hardware deals on acehardware.com?

Ask an AI agent connected to Reduck to run reduck/acehardware.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acehardware.com/list_deals

### Is there a acehardware.com API to list Ace Hardware deals?

You do not need one. "List Ace Hardware deals" drives the real acehardware.com pages in a browser, so it works whether or not acehardware.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, store, filters, currency, tab_name, has_next_page, total_results.

### Do I need to be logged in to acehardware.com?

No. It only uses pages of acehardware.com that are reachable without signing in.

### Does it change anything on acehardware.com, or only read data?

It only reads. It looks things up on acehardware.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acehardware.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acehardware.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acehardware.com/list_deals
