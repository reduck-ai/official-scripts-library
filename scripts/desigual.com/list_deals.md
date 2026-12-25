# List Desigual deals

Automatically list Desigual deals on desigual.com. List the products of the reduced-price pages of the online store of Desigual (desigual.com), one page at a time: each product's id and link (Get Desigual product takes both), name, price, price before the discount, lowest price of the last 30 days when the store gives it, pictures and colour. tabs lists these pages as the store's menu links them (special prices, sales and outlet, for women, men and kids, and their categories), each with its id: pass one back as tab to read that page only. Without tab, the women's special prices or sales are read. The store also puts products at full price on some of these pages, above all the categories: their list_price is null. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page. country reads the store of another country in Desigual's country picker; without it, Spain. An unknown tab is refused with the list of the ones online. Cards show no stock, delivery or rating, so these fields are null.

- Site: desigual.com
- Address: `reduck/desigual.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/desigual.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/desigual.com/list_deals
```

## Input

- `tab` (string, optional): A reduced-price page, by its id from tabs. Omit for the first one.
- `sort` (string, optional): Order of the products: recommended (the store's own), price_asc, price_desc or newest. The store sorts by the price before the discount.
- `limit` (integer, optional): Products read per page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `country` (string, optional): Country code (FR) of the store to read, from Desigual's country picker. Default: Spain (ES). IC is the Canary Islands.

## Output

- `tab` (string | null, required)
- `url` (string | null, required): The page read. Null when the store has no reduced-price page now.
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_products` (integer | null, required): The count of the whole tab, products at full price included. Null when the page lists no product and gives no count, as past the last page.

## FAQ

### What does "List Desigual deals" do?

List the products of the reduced-price pages of the online store of Desigual (desigual.com), one page at a time: each product's id and link (Get Desigual product takes both), name, price, price before the discount, lowest price of the last 30 days when the store gives it, pictures and colour. tabs lists these pages as the store's menu links them (special prices, sales and outlet, for women, men and kids, and their categories), each with its id: pass one back as tab to read that page only. Without tab, the women's special prices or sales are read. The store also puts products at full price on some of these pages, above all the categories: their list_price is null. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page. country reads the store of another country in Desigual's country picker; without it, Spain. An unknown tab is refused with the list of the ones online. Cards show no stock, delivery or rating, so these fields are null.

### How do I automatically list Desigual deals on desigual.com?

Ask an AI agent connected to Reduck to run reduck/desigual.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/desigual.com/list_deals

### Is there a desigual.com API to list Desigual deals?

You do not need one. "List Desigual deals" drives the real desigual.com pages in a browser, so it works whether or not desigual.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, country.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_products.

### Do I need to be logged in to desigual.com?

No. It only uses pages of desigual.com that are reachable without signing in.

### Does it change anything on desigual.com, or only read data?

It only reads. It looks things up on desigual.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/desigual.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/desigual.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/desigual.com/list_deals
