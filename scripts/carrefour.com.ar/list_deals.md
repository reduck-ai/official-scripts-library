# List Carrefour Argentina deals

Automatically list Carrefour Argentina deals on carrefour.com.ar. List the products on offer at Carrefour Argentina (carrefour.com.ar), supermarket, electronics, home and clothing, from the pages under Ofertas in its menu, 16 a page. tabs lists the offers pages the menu has now (for example the online exclusives, or "2do al 70% en seleccionados"), each with its id: pass one back as tab to read that page only; without it, the script reads the first one. Each deal has its id, link, name, brand, price in Argentine pesos, the regular price before the discount, picture, badges, promotions in the site's words, seller and rating. price is what any shopper pays for one unit: for a multi-buy ("2do al 70%", "3x2") or a Mi CRF members offer it stays the regular price, and the lower price is in promotions with its condition; list_price is null when no unconditional discount lowers the price. Takes the site's sort orders and filters. The offers pages change with each campaign: an unknown tab is refused with the list of the ones online. An empty list means that the page has no offer now.

- Site: carrefour.com.ar
- Address: `reduck/carrefour.com.ar/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.com.ar/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs. Default: the first one of the menu.
- `page` (integer, optional): Result page, 16 products a page; the site serves 50 pages at most. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance (the default), sales, newest, discount, price high to low, price low to high, name A to Z, name Z to A.
- `filters` (array, optional): The site's filters, each as key:value from filters of an earlier call, for example "brand:colgate" or "priceRange:1000 TO 5000" (in pesos). Values of one filter are alternatives; different filters all apply. A value the site does not know gives no result.
- `include_filters` (boolean, optional): Also return the filters this page offers, with their values and counts.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The offers pages of the site's menu.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `filters` (array | null, optional): The filters this page offers. Null unless include_filters is set.

## FAQ

### What does "List Carrefour Argentina deals" do?

List the products on offer at Carrefour Argentina (carrefour.com.ar), supermarket, electronics, home and clothing, from the pages under Ofertas in its menu, 16 a page. tabs lists the offers pages the menu has now (for example the online exclusives, or "2do al 70% en seleccionados"), each with its id: pass one back as tab to read that page only; without it, the script reads the first one. Each deal has its id, link, name, brand, price in Argentine pesos, the regular price before the discount, picture, badges, promotions in the site's words, seller and rating. price is what any shopper pays for one unit: for a multi-buy ("2do al 70%", "3x2") or a Mi CRF members offer it stays the regular price, and the lower price is in promotions with its condition; list_price is null when no unconditional discount lowers the price. Takes the site's sort orders and filters. The offers pages change with each campaign: an unknown tab is refused with the list of the ones online. An empty list means that the page has no offer now.

### How do I automatically list Carrefour Argentina deals on carrefour.com.ar?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.ar/list_deals

### Is there a carrefour.com.ar API to list Carrefour Argentina deals?

You do not need one. "List Carrefour Argentina deals" drives the real carrefour.com.ar pages in a browser, so it works whether or not carrefour.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters, include_filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, has_next_page, total_results.

### Do I need to be logged in to carrefour.com.ar?

No. It only uses pages of carrefour.com.ar that are reachable without signing in.

### Does it change anything on carrefour.com.ar, or only read data?

It only reads. It looks things up on carrefour.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.com.ar/list_deals
