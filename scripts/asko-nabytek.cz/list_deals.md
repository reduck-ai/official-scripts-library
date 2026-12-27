# List ASKO - NÁBYTEK deals

Automatically list ASKO - NÁBYTEK deals on asko-nabytek.cz. List the products of the promotions of the Czech furniture shop ASKO - NÁBYTEK (asko-nabytek.cz), one page of 13 at a time: its clearance (Výprodej) by default, or another promotion of its home page by the id from tabs (current leaflet, special offers, last chance, promo code sales; they change with the shop's events). Each deal has its name, URL, id, price in Czech crowns, the crossed-out price before the discount with its label, picture, badges and colours. In a promo code sale, price is what anyone pays without the code, list_price is null, and price_with_code and promo_code give the offer. Optional: sort (cheapest or most expensive first). Pass next_cursor back as cursor for the next page; it is null on the last page. A product that a promotion lists without a reduced price has a null list_price. An empty list means the promotion holds no product.

- Site: asko-nabytek.cz
- Address: `reduck/asko-nabytek.cz/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asko-nabytek.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/list_deals
```

## Input

- `tab` (string, optional): A promotion of the shop, by its id from tabs. The default is the clearance, vyprodej.
- `sort` (string, optional): p-asc: cheapest first (Nejlevnější). p-desc: most expensive first (Nejdražší). Omit for the shop's default, best sellers first (Nejprodávanější).
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The promotions of the shop's home page.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `title` (string | null, optional): The title of the promotion's page.

## FAQ

### What does "List ASKO - NÁBYTEK deals" do?

List the products of the promotions of the Czech furniture shop ASKO - NÁBYTEK (asko-nabytek.cz), one page of 13 at a time: its clearance (Výprodej) by default, or another promotion of its home page by the id from tabs (current leaflet, special offers, last chance, promo code sales; they change with the shop's events). Each deal has its name, URL, id, price in Czech crowns, the crossed-out price before the discount with its label, picture, badges and colours. In a promo code sale, price is what anyone pays without the code, list_price is null, and price_with_code and promo_code give the offer. Optional: sort (cheapest or most expensive first). Pass next_cursor back as cursor for the next page; it is null on the last page. A product that a promotion lists without a reduced price has a null list_price. An empty list means the promotion holds no product.

### How do I automatically list ASKO - NÁBYTEK deals on asko-nabytek.cz?

Ask an AI agent connected to Reduck to run reduck/asko-nabytek.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/list_deals

### Is there a asko-nabytek.cz API to list ASKO - NÁBYTEK deals?

You do not need one. "List ASKO - NÁBYTEK deals" drives the real asko-nabytek.cz pages in a browser, so it works whether or not asko-nabytek.cz offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor.

### Do I need to be logged in to asko-nabytek.cz?

No. It only uses pages of asko-nabytek.cz that are reachable without signing in.

### Does it change anything on asko-nabytek.cz, or only read data?

It only reads. It looks things up on asko-nabytek.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asko-nabytek.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asko-nabytek.cz/list_deals
