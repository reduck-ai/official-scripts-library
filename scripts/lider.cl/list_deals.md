# List Lider deals

Automatically list Lider deals on lider.cl. List the products Lider (Walmart Chile, lider.cl) sells below their regular price, one page of a category at a time: Lider has no deals page and no filter of reduced products, so this reads a category and keeps the products that show a price before the discount. Each deal has its id, name, URL, brand, seller, price and price before the discount in Chilean pesos, the saving and the badge as Lider writes them (for example "Ahorra $200", "Rebaja"), unit price, picture, rating, review count, availability, pickup and delivery lines. Without tab it reads the Tecnología category; tabs lists the subcategories of the category read, whose id goes back as tab. Pass next_cursor back as cursor for the next page; it is null on the last page.

- Site: lider.cl
- Address: `reduck/lider.cl/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lider.cl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lider.cl/list_deals
```

## Input

- `tab` (string, optional): A category of Lider, by its id from tabs (for example 8175033_44699651, Tv), or a main category id (8175033 Tecnología, 45669105 Frescos, lácteos y fiambrería). Omit for Tecnología.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `category` (string | null, optional)
- `products_on_page` (integer, optional): How many products the category page held, deals or not.

## FAQ

### What does "List Lider deals" do?

List the products Lider (Walmart Chile, lider.cl) sells below their regular price, one page of a category at a time: Lider has no deals page and no filter of reduced products, so this reads a category and keeps the products that show a price before the discount. Each deal has its id, name, URL, brand, seller, price and price before the discount in Chilean pesos, the saving and the badge as Lider writes them (for example "Ahorra $200", "Rebaja"), unit price, picture, rating, review count, availability, pickup and delivery lines. Without tab it reads the Tecnología category; tabs lists the subcategories of the category read, whose id goes back as tab. Pass next_cursor back as cursor for the next page; it is null on the last page.

### How do I automatically list Lider deals on lider.cl?

Ask an AI agent connected to Reduck to run reduck/lider.cl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lider.cl/list_deals

### Is there a lider.cl API to list Lider deals?

You do not need one. "List Lider deals" drives the real lider.cl pages in a browser, so it works whether or not lider.cl offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, category, currency, next_cursor, products_on_page.

### Do I need to be logged in to lider.cl?

No. It only uses pages of lider.cl that are reachable without signing in.

### Does it change anything on lider.cl, or only read data?

It only reads. It looks things up on lider.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lider.cl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lider.cl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lider.cl/list_deals
