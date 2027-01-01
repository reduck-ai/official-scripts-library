# List Alo Yoga deals

Automatically list Alo Yoga deals on aloyoga.com. List the reduced products of Alo Yoga's sale pages (aloyoga.com, US activewear brand), one page at a time: each product's id, URL (which Get Alo Yoga product takes), name with the colour, price and price before the discount, currency, pictures, sizes and stock label ("Sold Out", "Almost Gone"). tabs lists the sale pages the store has now (Women's Sale, Men's Sale, sale leggings, bras, jackets…) with their number of products: pass the id of one as tab. Without tab it reads Women's Sale. A sale page can also hold products with no price before a discount: they are left out, so a page can have fewer deals than its limit. The store's sort orders and filters (size, color, fabric, percent off) apply. country gives the prices for delivery to another country. When a sale page has no reduced product, deals is empty.

- Site: aloyoga.com
- Address: `reduck/aloyoga.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aloyoga.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/list_deals
```

## Input

- `tab` (string, optional): A sale page of the store, by its id from tabs, for example mens-sale. Default: Women's Sale.
- `page` (integer, optional): Page of the list, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the store: DEFAULT, PRICE_LOW_TO_HIGH, PRICE_HIGH_TO_LOW, NEWEST, BEST_SELLING.
- `limit` (integer, optional): Products read per page. Keep the same limit from one page to the next.
- `country` (string, optional): A country code (FR) for delivery to another country, from the store's "Ship To" list.
- `filters` (array, optional): Filters of the store as group:value, taken from filters of an earlier call, for example "Percent Off:30-40%" or "color:black". Values of one group are alternatives; different groups all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The sale pages the store has now.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_products` (integer, required): The number of products the sale page counts.
- `title` (string | null, optional)
- `filters` (array, optional)

## FAQ

### What does "List Alo Yoga deals" do?

List the reduced products of Alo Yoga's sale pages (aloyoga.com, US activewear brand), one page at a time: each product's id, URL (which Get Alo Yoga product takes), name with the colour, price and price before the discount, currency, pictures, sizes and stock label ("Sold Out", "Almost Gone"). tabs lists the sale pages the store has now (Women's Sale, Men's Sale, sale leggings, bras, jackets…) with their number of products: pass the id of one as tab. Without tab it reads Women's Sale. A sale page can also hold products with no price before a discount: they are left out, so a page can have fewer deals than its limit. The store's sort orders and filters (size, color, fabric, percent off) apply. country gives the prices for delivery to another country. When a sale page has no reduced product, deals is empty.

### How do I automatically list Alo Yoga deals on aloyoga.com?

Ask an AI agent connected to Reduck to run reduck/aloyoga.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/list_deals

### Is there a aloyoga.com API to list Alo Yoga deals?

You do not need one. "List Alo Yoga deals" drives the real aloyoga.com pages in a browser, so it works whether or not aloyoga.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, country, filters.

### What does it return?

It returns tab, url, tabs, deals, title, filters, has_next_page, total_products.

### Do I need to be logged in to aloyoga.com?

No. It only uses pages of aloyoga.com that are reachable without signing in.

### Does it change anything on aloyoga.com, or only read data?

It only reads. It looks things up on aloyoga.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aloyoga.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aloyoga.com/list_deals
