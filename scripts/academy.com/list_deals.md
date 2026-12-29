# List Academy deals

Automatically list Academy deals on academy.com. List the products on the deals pages of Academy Sports + Outdoors (academy.com, US), one page of about 30 at a time: Big Fun Deals by default, or another deals page (Clearance, or one department of either) by its id from tabs. Each product has its name, link, image, price in US dollars, the regular price and the savings line when the site shows them, its deal labels, the note "Our Price In Cart" when some colors cost less in the cart, rating, review count and free shipping. Returns the deals pages the site has in its menu, the total count, page count, has_next_page and the filters the page offers, each value with its count and the string to pass back. A product with a range of prices shows no regular price: Get Academy product gives it for each variant.

- Site: academy.com
- Address: `reduck/academy.com/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/academy.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/academy.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example academy-clearance or hot-deals/hunting-outdoors). Omit for Big Fun Deals.
- `page` (integer, optional): Page of products, from 1. page_count and has_next_page say when to stop.
- `sort` (any, optional): The site's sort orders.
- `filters` (array, optional): Filters to apply, each as <filter id>:<value>, taken from the filters an earlier call returns (for example "facet_Brand:Nike" or "facet_Price:20 TO 49.99").

## Output

- `tab` (string, required): The deals page that was read, by its id.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages in the site's menu.
- `deals` (array, required): The products of the page, in the site's order.
- `filters` (array, required)
- `currency` (string, required): The currency of price, as a code: USD.
- `page_count` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The site's count of products on this deals page for the filters.

## FAQ

### What does "List Academy deals" do?

List the products on the deals pages of Academy Sports + Outdoors (academy.com, US), one page of about 30 at a time: Big Fun Deals by default, or another deals page (Clearance, or one department of either) by its id from tabs. Each product has its name, link, image, price in US dollars, the regular price and the savings line when the site shows them, its deal labels, the note "Our Price In Cart" when some colors cost less in the cart, rating, review count and free shipping. Returns the deals pages the site has in its menu, the total count, page count, has_next_page and the filters the page offers, each value with its count and the string to pass back. A product with a range of prices shows no regular price: Get Academy product gives it for each variant.

### How do I automatically list Academy deals on academy.com?

Ask an AI agent connected to Reduck to run reduck/academy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/list_deals

### Is there a academy.com API to list Academy deals?

You do not need one. "List Academy deals" drives the real academy.com pages in a browser, so it works whether or not academy.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to academy.com?

No. It only uses pages of academy.com that are reachable without signing in.

### Does it change anything on academy.com, or only read data?

It only reads. It looks things up on academy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/academy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/academy.com/list_deals
