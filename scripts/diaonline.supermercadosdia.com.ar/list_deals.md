# List Dia Argentina deals

Automatically list Dia Argentina deals on diaonline.supermercadosdia.com.ar. List the products on offer at Dia Online (diaonline.supermercadosdia.com.ar), the online shop of the Dia supermarkets in Argentina, from its Ofertas page, 16 a page. tabs lists the offers that page has now (its tabs such as "2x1" or "Hasta 45%", its banners, and the ClubDia prices), each with its id: pass one back as tab to read it; without it, the script reads the first one. Each deal has its id, link, name, brand, barcode, price in Argentine pesos, the struck-through price and percentage, multi-buy promotions in the site's words, badges, price per litre or kilo, seller, picture and category. price is what the site shows for one unit: for a multi-buy ("2x1", "2do al 70%") with no other discount it stays the regular price and list_price is null, with the offer in promotions. members_only is true when the price shown is the one of the free ClubDia programme. Takes the site's sort orders and filters. The offers change with each campaign: an unknown tab is refused with the list of the current ones. An empty list means that the tab has no offer now.

- Site: diaonline.supermercadosdia.com.ar
- Address: `reduck/diaonline.supermercadosdia.com.ar/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/diaonline.supermercadosdia.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/list_deals
```

## Input

- `tab` (string, optional): An offer of the page, by its id from tabs. Default: the first one.
- `page` (integer, optional): Result page, 16 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance, sales, newest, discount, price high to low, price low to high, name A to Z, name Z to A. Default: the one the offer opens with, most often discount.
- `filters` (array, optional): The site's filters, each as key:value from filters of an earlier call, for example "category-1:bebidas" or "priceRange:1000 TO 5000" (in pesos). Values of one filter are alternatives; different filters all apply. A value the site does not know gives no result.
- `include_filters` (boolean, optional): Also return the filters this offer has, with their values and counts.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The offers of the site's Ofertas page and menu. A banner has the shop's own name for its products.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `filters` (array | null, optional): The filters this offer has. Null unless include_filters is set.

## FAQ

### What does "List Dia Argentina deals" do?

List the products on offer at Dia Online (diaonline.supermercadosdia.com.ar), the online shop of the Dia supermarkets in Argentina, from its Ofertas page, 16 a page. tabs lists the offers that page has now (its tabs such as "2x1" or "Hasta 45%", its banners, and the ClubDia prices), each with its id: pass one back as tab to read it; without it, the script reads the first one. Each deal has its id, link, name, brand, barcode, price in Argentine pesos, the struck-through price and percentage, multi-buy promotions in the site's words, badges, price per litre or kilo, seller, picture and category. price is what the site shows for one unit: for a multi-buy ("2x1", "2do al 70%") with no other discount it stays the regular price and list_price is null, with the offer in promotions. members_only is true when the price shown is the one of the free ClubDia programme. Takes the site's sort orders and filters. The offers change with each campaign: an unknown tab is refused with the list of the current ones. An empty list means that the tab has no offer now.

### How do I automatically list Dia Argentina deals on diaonline.supermercadosdia.com.ar?

Ask an AI agent connected to Reduck to run reduck/diaonline.supermercadosdia.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/list_deals

### Is there a diaonline.supermercadosdia.com.ar API to list Dia Argentina deals?

You do not need one. "List Dia Argentina deals" drives the real diaonline.supermercadosdia.com.ar pages in a browser, so it works whether or not diaonline.supermercadosdia.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters, include_filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, has_next_page, total_results.

### Do I need to be logged in to diaonline.supermercadosdia.com.ar?

No. It only uses pages of diaonline.supermercadosdia.com.ar that are reachable without signing in.

### Does it change anything on diaonline.supermercadosdia.com.ar, or only read data?

It only reads. It looks things up on diaonline.supermercadosdia.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/diaonline.supermercadosdia.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/diaonline.supermercadosdia.com.ar/list_deals
