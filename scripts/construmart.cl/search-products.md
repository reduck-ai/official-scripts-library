# Search Construmart products

Automatically search Construmart products on construmart.cl. Search construmart.cl (Chile, building materials and tools) by free text or SKU. Returns one page of up to 20 products with SKU, name, link, brand, price, price before a discount, coupon (a lower price per unit from a quantity), price per m² for floors, pictures and stock line, with the total and whether there is a next page. Prices and stock depend on the Construmart shop: store picks one (LA FLORIDA, in Santiago, by default), and ships_to names it. Optional: sort, price range, and the site's own filters, which include_filters lists. For some searches the site opens a category or a product instead of results: opened says which, and items holds what that page sells. A product out of stock shows no price. Prices are in Chilean pesos. No match returns an empty list.

- Site: construmart.cl
- Address: `reduck/construmart.cl/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/construmart.cl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/construmart.cl/search-products
```

## Input

- `query` (string, required): What to search for, in Spanish, or a SKU.
- `page` (integer, optional): The page of results, from 1. A page has 20 products.
- `sort` (string, optional): The site's sort: relevance (search results only), position (Recomendados, categories only), price, brand, orden_vendidos (best sellers), orden_destacado (featured). Omit for the site's default. The output's sorts gives those of these results.
- `limit` (integer, optional): The most products to return from the page.
- `order` (string, optional): The direction of the sort.
- `store` (string, optional): The Construmart shop whose prices and stock to show, by its name in the site's shop picker. Construmart shows no price without one. One of: LAS REJAS, LAS CONDES, LA FLORIDA, BUIN ERRAZURIZ, BUIN RODRIGUEZ, MELIPILLA, CAMINO MELIPILLA, COLINA, DEPARTAMENTAL, PEÑAFLOR (Santiago region), ARICA, IQUIQUE, ANTOFAGASTA, CALAMA, COPIAPO, OVALLE, LA SERENA, EL BELLOTO, LLO-LLEO, RANCAGUA, LINARES, CURICO, MOLINA, TALCA, CHILLAN, LOS ANGELES, TALCAHUANO, HUALPÉN, SAN PEDRO DE LA PAZ, TEMUCO, OSORNO, PUERTO MONTT.
- `filters` (array, optional): The site's filters, as group:value (brand:386), taken from the filters of an earlier call with include_filters. Values of one group are combined as the page does.
- `maxPrice` (number, optional): Maximum price, in Chilean pesos.
- `minPrice` (number, optional): Minimum price, in Chilean pesos.
- `include_filters` (boolean, optional): Also return the filters the site offers for these results.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `sorts` (array, required): The sorts the site offers for these results.
- `store` (string, required)
- `opened` (string, required): What the site opened for the search: search, category or product.
- `filters` (array | null, required): The filters the site offers for these results. Null unless include_filters is true.
- `heading` (string, required): The heading of the page the site opened.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Construmart products" do?

Search construmart.cl (Chile, building materials and tools) by free text or SKU. Returns one page of up to 20 products with SKU, name, link, brand, price, price before a discount, coupon (a lower price per unit from a quantity), price per m² for floors, pictures and stock line, with the total and whether there is a next page. Prices and stock depend on the Construmart shop: store picks one (LA FLORIDA, in Santiago, by default), and ships_to names it. Optional: sort, price range, and the site's own filters, which include_filters lists. For some searches the site opens a category or a product instead of results: opened says which, and items holds what that page sells. A product out of stock shows no price. Prices are in Chilean pesos. No match returns an empty list.

### How do I automatically search Construmart products on construmart.cl?

Ask an AI agent connected to Reduck to run reduck/construmart.cl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/construmart.cl/search-products

### Is there a construmart.cl API to search Construmart products?

You do not need one. "Search Construmart products" drives the real construmart.cl pages in a browser, so it works whether or not construmart.cl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, order, store, filters, maxPrice, minPrice, include_filters.

### What does it return?

It returns url, page, items, query, sorts, store, opened, filters, heading, has_next_page, total_results.

### Do I need to be logged in to construmart.cl?

No. It only uses pages of construmart.cl that are reachable without signing in.

### Does it change anything on construmart.cl, or only read data?

It only reads. It looks things up on construmart.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/construmart.cl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/construmart.cl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/construmart.cl/search-products
