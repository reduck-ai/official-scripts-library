# Search Farmacity products

Automatically search Farmacity products on farmacity.com. Search Farmacity (farmacity.com), the Argentine pharmacy and beauty chain, by free text or barcode, 24 results a page, with the site's sort orders and filters (department, category, brand, price and the product's own attributes). Returns the total count, has_next_page and, for each product, its id, link, name, brand, barcode, price in Argentine pesos, the struck-through price when a discount lowers it, promotions in the site's words, badges ("Receta obligatoria", "Solo retiro en tienda"…), sizes or colours, and pictures. price is what one unit costs: the saving of a multi-buy ("2x1", "3x2") is only in promotions, with the units to buy. A promotion whose label says "Tu Farmacity" is for members of that free programme, and its lower price is the one the site shows. A product with sizes or colours has the price of the first one in stock. A product out of stock has available false and no price, as on the site. For some brand names the site opens a page of its own: redirect_url then names it, and the items are the products of that page. Sponsored results are left out. The cards show no rating, delivery or delivery place: those fields are null, and Get Farmacity product gives them. A search with no match returns an empty list. Set include_filters to get the filter values to pass back in filters.

- Site: farmacity.com
- Address: `reduck/farmacity.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farmacity.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farmacity.com/search-products
```

## Input

- `query` (string, required): The words to search for, in Spanish, for example "shampoo", or a barcode.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): The site's sort orders: relevance (Relevancia), best_selling (Ventas), newest (Fecha de release), discount (Descuento, largest first), price or name.
- `limit` (integer, optional): Products per page.
- `filters` (array, optional): The site's filters, each as id:value from filters of an earlier call, for example "brand:elvive" or "price:5000:9000". Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search, with their values and counts.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array | null, required): Null unless include_filters is set.
- `redirect_url` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Farmacity products" do?

Search Farmacity (farmacity.com), the Argentine pharmacy and beauty chain, by free text or barcode, 24 results a page, with the site's sort orders and filters (department, category, brand, price and the product's own attributes). Returns the total count, has_next_page and, for each product, its id, link, name, brand, barcode, price in Argentine pesos, the struck-through price when a discount lowers it, promotions in the site's words, badges ("Receta obligatoria", "Solo retiro en tienda"…), sizes or colours, and pictures. price is what one unit costs: the saving of a multi-buy ("2x1", "3x2") is only in promotions, with the units to buy. A promotion whose label says "Tu Farmacity" is for members of that free programme, and its lower price is the one the site shows. A product with sizes or colours has the price of the first one in stock. A product out of stock has available false and no price, as on the site. For some brand names the site opens a page of its own: redirect_url then names it, and the items are the products of that page. Sponsored results are left out. The cards show no rating, delivery or delivery place: those fields are null, and Get Farmacity product gives them. A search with no match returns an empty list. Set include_filters to get the filter values to pass back in filters.

### How do I automatically search Farmacity products on farmacity.com?

Ask an AI agent connected to Reduck to run reduck/farmacity.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmacity.com/search-products

### Is there a farmacity.com API to search Farmacity products?

You do not need one. "Search Farmacity products" drives the real farmacity.com pages in a browser, so it works whether or not farmacity.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, include_filters.

### What does it return?

It returns page, items, query, filters, redirect_url, has_next_page, total_results.

### Do I need to be logged in to farmacity.com?

No. It only uses pages of farmacity.com that are reachable without signing in.

### Does it change anything on farmacity.com, or only read data?

It only reads. It looks things up on farmacity.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farmacity.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmacity.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farmacity.com/search-products
