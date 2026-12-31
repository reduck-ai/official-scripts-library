# List Breville deals

Automatically list Breville deals on breville.com. List the products that breville.com sells now below their regular price, one page of 24 at a time, in its Australian store or, with country, in its New Zealand, US or Canadian one. Each deal has its name, link, model (sku), price and the struck-through price before the discount, the discount, picture, colour and category. The colours of a product are one deal, as on the sale page. tabs gives the sale pages the store has now, such as Boxing Day Sale: pass the id of one as tab to read that page only. Optional sort and filters by product category and colour. Pass next_cursor back as cursor for the next page; it is null on the last one. With no product on sale, deals is empty.

- Site: breville.com
- Address: `reduck/breville.com/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/breville.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/breville.com/list_deals
```

## Input

- `tab` (string, optional): A sale page of the store, by its id from tabs. Omit for every reduced product.
- `sort` (string, optional): Sort order: the store's own (featured), price from low to high, or price from high to low.
- `color` (array, optional): Colours to keep, as filters.colors gives them.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `country` (string, optional): The country to deliver to, which chooses the store and its currency: AU (default), NZ, US or CA.
- `category` (array, optional): Product categories to keep, as filters.categories gives them.

## Output

- `tab` (string | null, required): The sale page read. Null for every reduced product.
- `url` (string, required)
- `tabs` (array, required): The sale pages of the store.
- `deals` (array, required)
- `filters` (object, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List Breville deals" do?

List the products that breville.com sells now below their regular price, one page of 24 at a time, in its Australian store or, with country, in its New Zealand, US or Canadian one. Each deal has its name, link, model (sku), price and the struck-through price before the discount, the discount, picture, colour and category. The colours of a product are one deal, as on the sale page. tabs gives the sale pages the store has now, such as Boxing Day Sale: pass the id of one as tab to read that page only. Optional sort and filters by product category and colour. Pass next_cursor back as cursor for the next page; it is null on the last one. With no product on sale, deals is empty.

### How do I automatically list Breville deals on breville.com?

Ask an AI agent connected to Reduck to run reduck/breville.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breville.com/list_deals

### Is there a breville.com API to list Breville deals?

You do not need one. "List Breville deals" drives the real breville.com pages in a browser, so it works whether or not breville.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, color, cursor, country, category.

### What does it return?

It returns tab, url, tabs, deals, filters, currency, next_cursor, total_results.

### Do I need to be logged in to breville.com?

No. It only uses pages of breville.com that are reachable without signing in.

### Does it change anything on breville.com, or only read data?

It only reads. It looks things up on breville.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/breville.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breville.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/breville.com/list_deals
