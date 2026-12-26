# List FragranceNet deals

Automatically list FragranceNet deals on fragrancenet.com. List the products on the deals pages of FragranceNet.com: its 50% off specials by default, or another deals page by its id from tabs (clearance, beauty-bargains). Returns one page of up to 24 products, in the store's order: item number, URL, name, brand, pictures, rating, review count, number of sizes, badge, stock label and the discount line of the card, for example "Up to 63% OFF Retail" (the best discount among its sizes). The store shows no price on these cards, only the discount: price and list_price are null, and Get FragranceNet product gives the price and the retail price of every size. A card with "Save Today!" states no percentage. tabs lists the deals pages in the store's menu; sort_options and filter_groups list what the page offers. An empty list means that the page has no product now, or that the page number is past the last one.

- Site: fragrancenet.com
- Address: `reduck/fragrancenet.com/list_deals`
- Updated: 2026-12-24 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fragrancenet.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs.
- `page` (integer, optional): Page of the list, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): pop (top sellers, the default), new (new arrivals), name (brand name), review (number of reviews), rating (star rating).
- `filters` (array, optional): Filters by their value in filter_groups of the same tab, for example 1f!6R (men).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sort_options` (array, optional)
- `filter_groups` (array, optional)

## FAQ

### What does "List FragranceNet deals" do?

List the products on the deals pages of FragranceNet.com: its 50% off specials by default, or another deals page by its id from tabs (clearance, beauty-bargains). Returns one page of up to 24 products, in the store's order: item number, URL, name, brand, pictures, rating, review count, number of sizes, badge, stock label and the discount line of the card, for example "Up to 63% OFF Retail" (the best discount among its sizes). The store shows no price on these cards, only the discount: price and list_price are null, and Get FragranceNet product gives the price and the retail price of every size. A card with "Save Today!" states no percentage. tabs lists the deals pages in the store's menu; sort_options and filter_groups list what the page offers. An empty list means that the page has no product now, or that the page number is past the last one.

### How do I automatically list FragranceNet deals on fragrancenet.com?

Ask an AI agent connected to Reduck to run reduck/fragrancenet.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/list_deals

### Is there a fragrancenet.com API to list FragranceNet deals?

You do not need one. "List FragranceNet deals" drives the real fragrancenet.com pages in a browser, so it works whether or not fragrancenet.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, title, total_pages, sort_options, filter_groups, has_next_page, total_results.

### Do I need to be logged in to fragrancenet.com?

No. It only uses pages of fragrancenet.com that are reachable without signing in.

### Does it change anything on fragrancenet.com, or only read data?

It only reads. It looks things up on fragrancenet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fragrancenet.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fragrancenet.com/list_deals
