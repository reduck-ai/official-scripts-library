# List Brooks Brothers deals

Automatically list Brooks Brothers deals on brooksbrothers.com. List the reduced products of the sale of Brooks Brothers (brooksbrothers.com, US clothing store), one page of 24 at a time, with the store's sort orders and its filters. Each deal has its item number and link (Get Brooks Brothers product takes both), name, price in US dollars, the struck-through price before the discount, the promotion that price does not include (coupon), badges, pictures, colors with a link to each, rating and review count. When the colors have different prices, the store shows a range and strikes no price: price is the first of the range, price_max the last, and list_price is null. tabs lists the sale pages of the store's menu (men's and women's clearance, dress shirts, suits, boys and more): pass a tab's id back as tab to read that one only. next_cursor is null on the last page. An empty list means that the page has no reduced product. Set include_filters to get the filter values. Cards show no stock or delivery line, so these fields are null: Get Brooks Brothers product gives them.

- Site: brooksbrothers.com
- Address: `reduck/brooksbrothers.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brooksbrothers.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs, for example "sale/mens". Omit for the whole sale.
- `sort` (string, optional): Sort order: best-sellers (Most Popular), featured, new-arrivals (Newest), highest-rated-bv (Top Rated), price-low-to-high, price-high-to-low. Omit for the order of the store.
- `limit` (integer, optional): Products per page. The store shows 24.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `refinements` (array, optional): Filters as id:value, from filters of a call with include_filters, for example "attributes.gender:Men" or "colors:Blue". Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters of the page and their values (sizes, colors, fits and more).

## Output

- `tab` (string, required)
- `url` (string, required): The page that was read.
- `tabs` (array, required): The pages of the sale section of the store's menu.
- `deals` (array, required): The reduced products in the order of the store. Empty when the sale page has none.
- `filters` (array | null, required): The filters of this page with their values, when include_filters is true. Pass id:value back in refinements.
- `heading` (string | null, required)
- `next_cursor` (integer | null, required): Null on the last page.
- `total_count` (integer | null, required): The number of products the store counts. Null when the page gives none, as past the last page.

## FAQ

### What does "List Brooks Brothers deals" do?

List the reduced products of the sale of Brooks Brothers (brooksbrothers.com, US clothing store), one page of 24 at a time, with the store's sort orders and its filters. Each deal has its item number and link (Get Brooks Brothers product takes both), name, price in US dollars, the struck-through price before the discount, the promotion that price does not include (coupon), badges, pictures, colors with a link to each, rating and review count. When the colors have different prices, the store shows a range and strikes no price: price is the first of the range, price_max the last, and list_price is null. tabs lists the sale pages of the store's menu (men's and women's clearance, dress shirts, suits, boys and more): pass a tab's id back as tab to read that one only. next_cursor is null on the last page. An empty list means that the page has no reduced product. Set include_filters to get the filter values. Cards show no stock or delivery line, so these fields are null: Get Brooks Brothers product gives them.

### How do I automatically list Brooks Brothers deals on brooksbrothers.com?

Ask an AI agent connected to Reduck to run reduck/brooksbrothers.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/list_deals

### Is there a brooksbrothers.com API to list Brooks Brothers deals?

You do not need one. "List Brooks Brothers deals" drives the real brooksbrothers.com pages in a browser, so it works whether or not brooksbrothers.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, refinements, include_filters.

### What does it return?

It returns tab, url, tabs, deals, filters, heading, next_cursor, total_count.

### Do I need to be logged in to brooksbrothers.com?

No. It only uses pages of brooksbrothers.com that are reachable without signing in.

### Does it change anything on brooksbrothers.com, or only read data?

It only reads. It looks things up on brooksbrothers.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brooksbrothers.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brooksbrothers.com/list_deals
