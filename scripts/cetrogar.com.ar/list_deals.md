# List Cetrogar deals

Automatically list Cetrogar deals on cetrogar.com.ar. List the products on offer at Cetrogar (cetrogar.com.ar), the Argentine store of appliances, electronics, furniture and tools, 20 a page, from the offers pages of its menu. tabs lists those the menu has now (its Ofertas listing, and each shelf of its seasonal offers page), each with its id: pass one back as tab to read it; without it, the script reads the first one. Each deal has its id, link, name, brand, price in Argentine pesos, the struck-through price and discount, the price without national taxes, picture, seller and category. A seasonal shelf can also hold a product with no struck-through price: its list_price is null. Takes the site's sort orders and filters, and a four-digit Argentine postcode (zipCode); without one, the results are those of the store's default place, named in ships_to. The offers pages change with each campaign: an unknown tab is refused with the list of the current ones. An empty list means that the page has no offer now. The store serves 50 pages at most.

- Site: cetrogar.com.ar
- Address: `reduck/cetrogar.com.ar/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cetrogar.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs. Omit for the first one.
- `page` (integer, optional): Result page, from 1.
- `sort` (string, optional): Sort order: score_desc (Relevancia), price_asc (Menor precio), price_desc (Mayor precio), orders_desc (Más vendidos), name_asc, name_desc, release_desc (Lo más nuevo), discount_desc (Mayor descuento).
- `limit` (integer, optional): Deals a page. The site shows 20. Keep the same value from one page to the next.
- `filters` (array, optional): Filters as key:value, taken from filters of an earlier call with include_filters, for example "brand:drean".
- `zipCode` (string, optional): Argentine postcode, four digits ("5000"). Omit for the store's default place.
- `include_filters` (boolean, optional): Also return the filters the page offers.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array | null, required): Null without include_filters.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Cetrogar deals" do?

List the products on offer at Cetrogar (cetrogar.com.ar), the Argentine store of appliances, electronics, furniture and tools, 20 a page, from the offers pages of its menu. tabs lists those the menu has now (its Ofertas listing, and each shelf of its seasonal offers page), each with its id: pass one back as tab to read it; without it, the script reads the first one. Each deal has its id, link, name, brand, price in Argentine pesos, the struck-through price and discount, the price without national taxes, picture, seller and category. A seasonal shelf can also hold a product with no struck-through price: its list_price is null. Takes the site's sort orders and filters, and a four-digit Argentine postcode (zipCode); without one, the results are those of the store's default place, named in ships_to. The offers pages change with each campaign: an unknown tab is refused with the list of the current ones. An empty list means that the page has no offer now. The store serves 50 pages at most.

### How do I automatically list Cetrogar deals on cetrogar.com.ar?

Ask an AI agent connected to Reduck to run reduck/cetrogar.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/list_deals

### Is there a cetrogar.com.ar API to list Cetrogar deals?

You do not need one. "List Cetrogar deals" drives the real cetrogar.com.ar pages in a browser, so it works whether or not cetrogar.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters, zipCode, include_filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, has_next_page, total_results.

### Do I need to be logged in to cetrogar.com.ar?

No. It only uses pages of cetrogar.com.ar that are reachable without signing in.

### Does it change anything on cetrogar.com.ar, or only read data?

It only reads. It looks things up on cetrogar.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cetrogar.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cetrogar.com.ar/list_deals
