# List Builders South Africa deals

Automatically list Builders South Africa deals on builders.co.za. List the products on promotion at Builders (builders.co.za), the South African home improvement and hardware retailer, on the deals pages of its menu, one page at a time: id, URL (for get-product), name, brand, price in rand, list_price before the reduction, savings, end date of the promotion, pictures, rating, review count, and the labels of the card (Delivery, Pickup). tabs lists the deals pages (paint, appliances, tools, bathroom and others), each with the id to pass as tab. Without tab, the script reads the first page of the menu's savings group, Best Deals. The site's own On Promotion filter is on: set all_products to true for every product of the page. Some promotions show no earlier price on the site, and their list_price is null. Pass next_cursor back as cursor, with the same other inputs, for the next page; it is null on the last one. A deals page with no product on promotion returns an empty list. Stock and some prices are those of Strubensvalley, 1724, the site's default place, which ships_to names.

- Site: builders.co.za
- Address: `reduck/builders.co.za/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/builders.co.za/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/builders.co.za/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for the first savings page of the menu, Best Deals.
- `sort` (string, optional): Sort order: relevance (Best Match, the default), price_asc or price_desc.
- `limit` (integer, optional): Products a page.
- `cursor` (string, optional): next_cursor of the previous page.
- `filters` (array, optional): Filters as code:value, taken from filters of the same page, for example 200:Bosch for the brand Bosch.
- `all_products` (boolean, optional): True for every product of the deals page, also those that are not on promotion.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required): The filters this page offers, with up to 40 values each.
- `next_cursor` (string | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List Builders South Africa deals" do?

List the products on promotion at Builders (builders.co.za), the South African home improvement and hardware retailer, on the deals pages of its menu, one page at a time: id, URL (for get-product), name, brand, price in rand, list_price before the reduction, savings, end date of the promotion, pictures, rating, review count, and the labels of the card (Delivery, Pickup). tabs lists the deals pages (paint, appliances, tools, bathroom and others), each with the id to pass as tab. Without tab, the script reads the first page of the menu's savings group, Best Deals. The site's own On Promotion filter is on: set all_products to true for every product of the page. Some promotions show no earlier price on the site, and their list_price is null. Pass next_cursor back as cursor, with the same other inputs, for the next page; it is null on the last one. A deals page with no product on promotion returns an empty list. Stock and some prices are those of Strubensvalley, 1724, the site's default place, which ships_to names.

### How do I automatically list Builders South Africa deals on builders.co.za?

Ask an AI agent connected to Reduck to run reduck/builders.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/builders.co.za/list_deals

### Is there a builders.co.za API to list Builders South Africa deals?

You do not need one. "List Builders South Africa deals" drives the real builders.co.za pages in a browser, so it works whether or not builders.co.za offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, filters, all_products.

### What does it return?

It returns tab, url, tabs, deals, filters, next_cursor, total_results.

### Do I need to be logged in to builders.co.za?

No. It only uses pages of builders.co.za that are reachable without signing in.

### Does it change anything on builders.co.za, or only read data?

It only reads. It looks things up on builders.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/builders.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/builders.co.za/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/builders.co.za/list_deals
