# List Courir deals

Automatically list Courir deals on courir.com. List the products of a deals page of Courir France (courir.com), 40 at a time: by default the first deals page of the store menu (today the Christmas offers, /fr/c/promotions-en-cours/), or another one by its id from tabs (for example outlet). Each product has its product id, link, brand, name, gender, category, price in euros and the price before the discount when the page shows one, the discount badge as the page writes it (for example "-21%" or "Jusqu'à -26%"), whether the price is a "from" price, labels (for example "Dernière chance"), rating, picture and whether it is an outlet product. Outlet products are sold at a low price without a price before a discount: their list_price is null. Also returns the deals pages of the store menu (tabs). Pass next_cursor back as cursor for the next 40; it is null at the end of the list. A deals page with no product grid returns deals empty. Texts are in French.

- Site: courir.com
- Address: `reduck/courir.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/courir.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/courir.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs (for example outlet). Omit for the first deals page of the store menu.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first products.

## Output

- `tab` (string | null, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages of the store menu, in the menu's order.
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next 40; null at the end of the list.

## FAQ

### What does "List Courir deals" do?

List the products of a deals page of Courir France (courir.com), 40 at a time: by default the first deals page of the store menu (today the Christmas offers, /fr/c/promotions-en-cours/), or another one by its id from tabs (for example outlet). Each product has its product id, link, brand, name, gender, category, price in euros and the price before the discount when the page shows one, the discount badge as the page writes it (for example "-21%" or "Jusqu'à -26%"), whether the price is a "from" price, labels (for example "Dernière chance"), rating, picture and whether it is an outlet product. Outlet products are sold at a low price without a price before a discount: their list_price is null. Also returns the deals pages of the store menu (tabs). Pass next_cursor back as cursor for the next 40; it is null at the end of the list. A deals page with no product grid returns deals empty. Texts are in French.

### How do I automatically list Courir deals on courir.com?

Ask an AI agent connected to Reduck to run reduck/courir.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/list_deals

### Is there a courir.com API to list Courir deals?

You do not need one. "List Courir deals" drives the real courir.com pages in a browser, so it works whether or not courir.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor.

### Do I need to be logged in to courir.com?

No. It only uses pages of courir.com that are reachable without signing in.

### Does it change anything on courir.com, or only read data?

It only reads. It looks things up on courir.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/courir.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/courir.com/list_deals
