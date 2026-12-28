# Search Dia Argentina products

Automatically search Dia Argentina products on diaonline.supermercadosdia.com.ar. Search Dia Online (diaonline.supermercadosdia.com.ar), the online shop of the Dia supermarkets in Argentina, by free text, barcode or product id, 16 results a page, with the site's sort orders and filters (department, category, brand, price range). Returns the total count, has_next_page and, for each product, its id, link, name, brand, barcode, price in Argentine pesos, the struck-through price and percentage when it is reduced, multi-buy promotions in the site's words, badges, price per litre or kilo, price without national taxes, seller, picture and category. price is what the site shows for one unit: the lower price of a multi-buy ("2x1", "Llevando 2 a $1.699/u") is only in promotions, and members_only is true when the price shown is the one of the free ClubDia programme. The first page of a search can start with up to 3 sponsored products, marked sponsored, before its 16 results. Some words, such as "galletitas", are answered by the site with a page of its own: the products of that page are then returned, with its link in url. Prices are those of a visitor who is not signed in; a delivery address can only be chosen in an account. The site shows no stock, rating or delivery line, so those fields are null. A search with no match returns an empty list.

- Site: diaonline.supermercadosdia.com.ar
- Address: `reduck/diaonline.supermercadosdia.com.ar/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/diaonline.supermercadosdia.com.ar/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/search-products
```

## Input

- `query` (string, required): Free text in Spanish ("leche descremada"), a barcode (EAN) or a product id.
- `page` (integer, optional): Result page, 16 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance (the default), sales, newest, discount, price high to low, price low to high, name A to Z, name Z to A.
- `limit` (integer, optional): Most products to return from the page, sponsored ones included. The default returns the whole page.
- `filters` (array, optional): The site's filters, each as key:value from filters of an earlier search, for example "brand:la-serenisima", "category-1:bebidas" or "priceRange:1000 TO 5000" (in pesos). Values of one filter are alternatives; different filters all apply. A value the site does not know gives no result.
- `include_filters` (boolean, optional): Also return the filters this search offers, with their values and counts.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Without the sponsored products.
- `filters` (array | null, optional): The filters this search offers. Null unless include_filters is set.

## FAQ

### What does "Search Dia Argentina products" do?

Search Dia Online (diaonline.supermercadosdia.com.ar), the online shop of the Dia supermarkets in Argentina, by free text, barcode or product id, 16 results a page, with the site's sort orders and filters (department, category, brand, price range). Returns the total count, has_next_page and, for each product, its id, link, name, brand, barcode, price in Argentine pesos, the struck-through price and percentage when it is reduced, multi-buy promotions in the site's words, badges, price per litre or kilo, price without national taxes, seller, picture and category. price is what the site shows for one unit: the lower price of a multi-buy ("2x1", "Llevando 2 a $1.699/u") is only in promotions, and members_only is true when the price shown is the one of the free ClubDia programme. The first page of a search can start with up to 3 sponsored products, marked sponsored, before its 16 results. Some words, such as "galletitas", are answered by the site with a page of its own: the products of that page are then returned, with its link in url. Prices are those of a visitor who is not signed in; a delivery address can only be chosen in an account. The site shows no stock, rating or delivery line, so those fields are null. A search with no match returns an empty list.

### How do I automatically search Dia Argentina products on diaonline.supermercadosdia.com.ar?

Ask an AI agent connected to Reduck to run reduck/diaonline.supermercadosdia.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/search-products

### Is there a diaonline.supermercadosdia.com.ar API to search Dia Argentina products?

You do not need one. "Search Dia Argentina products" drives the real diaonline.supermercadosdia.com.ar pages in a browser, so it works whether or not diaonline.supermercadosdia.com.ar offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, include_filters.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to diaonline.supermercadosdia.com.ar?

No. It only uses pages of diaonline.supermercadosdia.com.ar that are reachable without signing in.

### Does it change anything on diaonline.supermercadosdia.com.ar, or only read data?

It only reads. It looks things up on diaonline.supermercadosdia.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/diaonline.supermercadosdia.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/diaonline.supermercadosdia.com.ar/search-products
