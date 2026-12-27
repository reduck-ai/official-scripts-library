# List Boots Ireland deals

Automatically list Boots Ireland deals on boots.ie. List the products of a sale or offers page of Boots Ireland (boots.ie), 48 at a time, and the sale and offers pages of its menu in tabs. Without tab, reads the sale page, or the fragrance offers when Boots has no sale on. Returns the total count, the filters offered, and for each product its URL, name, brand, price in euro, the price before the discount with the saving when it is reduced, the promotion texts (multibuys, codes), rating, review count, picture and stock. On an offers page, a product with a promotion but no price cut has list_price null. Pass next_cursor back as cursor for the next products. A tab that is a campaign page with no product list is refused with an error. A page with no deal returns an empty list.

- Site: boots.ie
- Address: `reduck/boots.ie/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.ie/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.ie/list_deals
```

## Input

- `tab` (string, optional): The id of a sale or offers page, from tabs (its path on boots.ie, for example "sale/fragrance-sale"). Default: the sale page.
- `sort` (string, optional)
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first products.
- `filters` (array, optional): Filters of the left column, each as group:value, from the filters this script returns for the same tab (for example "brand:No7"). Values of one group are alternatives; different groups all apply.
- `price_max` (number, optional): Maximum price, in euro.
- `price_min` (number, optional): Minimum price, in euro.
- `in_stock_only` (boolean, optional): True to hide the items that are out of stock online.

## Output

- `tab` (string, required): The id of the page read.
- `url` (string, required)
- `tabs` (array, required): The sale and offers pages of Boots' menu. Pass id back as tab.
- `deals` (array, required)
- `total` (integer, required)
- `filters` (array, required): The filters offered on this page. Pass group:value back in filters.
- `currency` (string, required)
- `next_cursor` (integer | null, required): Null when there are no more products.

## FAQ

### What does "List Boots Ireland deals" do?

List the products of a sale or offers page of Boots Ireland (boots.ie), 48 at a time, and the sale and offers pages of its menu in tabs. Without tab, reads the sale page, or the fragrance offers when Boots has no sale on. Returns the total count, the filters offered, and for each product its URL, name, brand, price in euro, the price before the discount with the saving when it is reduced, the promotion texts (multibuys, codes), rating, review count, picture and stock. On an offers page, a product with a promotion but no price cut has list_price null. Pass next_cursor back as cursor for the next products. A tab that is a campaign page with no product list is refused with an error. A page with no deal returns an empty list.

### How do I automatically list Boots Ireland deals on boots.ie?

Ask an AI agent connected to Reduck to run reduck/boots.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.ie/list_deals

### Is there a boots.ie API to list Boots Ireland deals?

You do not need one. "List Boots Ireland deals" drives the real boots.ie pages in a browser, so it works whether or not boots.ie offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters, price_max, price_min, in_stock_only.

### What does it return?

It returns tab, url, tabs, deals, total, filters, currency, next_cursor.

### Do I need to be logged in to boots.ie?

No. It only uses pages of boots.ie that are reachable without signing in.

### Does it change anything on boots.ie, or only read data?

It only reads. It looks things up on boots.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.ie/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.ie/list_deals
