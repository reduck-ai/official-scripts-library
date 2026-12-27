# Search Brico Depôt Portugal products

Automatically search Brico Depôt Portugal products on bricodepot.pt. Search the catalogue of Brico Depôt Portugal (bricodepot.pt), its own products and those of its marketplace sellers, by free text, with the site's filters: category, price range and seller. Returns one page of 60 results in the site's order: total result and page counts, has_next_page, the categories to narrow the search with, and for each product its sku, name, link, price in euros, regular price before a discount, picture, labels (for example SUPER PR€ÇO, Outlet), brand, seller, barcode, and the pickup or free delivery line of its card. For tiles, floors and packs, price is what one box or pack costs, and unit_price is the price per m², piece or kilo that the site shows with it. The site shows no ratings, so rating is null. zipCode picks the nearest store, as the site's store picker does; ships_to names it, and it is the country without a zipCode. Sponsored products that the site sometimes inserts are not included. A search with no match returns an empty list. Pass a product's link or sku to Get Brico Depôt Portugal product.

- Site: bricodepot.pt
- Address: `reduck/bricodepot.pt/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricodepot.pt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/search-products
```

## Input

- `query` (string, required): Free-text search, for example "berbequim" or a barcode.
- `page` (integer, optional): Result page, 60 products per page. Stop when has_next_page is false.
- `seller` (string, optional): Keep only the products sold by Brico Depôt, or only those of its marketplace sellers.
- `zipCode` (string, optional): A Portuguese postcode, for example 4450-565: selects the nearest store, as the site's store picker does.
- `category` (string, optional): Category to keep, by its id from categories of an earlier result, for example "Ferramentas" or "Ferramentas /// Ferramentas elétricas".
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `ships_to` (string | null, required): The store or country the site's header names.
- `categories` (array, required): The categories of the results, to pass as category.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Brico Depôt Portugal products" do?

Search the catalogue of Brico Depôt Portugal (bricodepot.pt), its own products and those of its marketplace sellers, by free text, with the site's filters: category, price range and seller. Returns one page of 60 results in the site's order: total result and page counts, has_next_page, the categories to narrow the search with, and for each product its sku, name, link, price in euros, regular price before a discount, picture, labels (for example SUPER PR€ÇO, Outlet), brand, seller, barcode, and the pickup or free delivery line of its card. For tiles, floors and packs, price is what one box or pack costs, and unit_price is the price per m², piece or kilo that the site shows with it. The site shows no ratings, so rating is null. zipCode picks the nearest store, as the site's store picker does; ships_to names it, and it is the country without a zipCode. Sponsored products that the site sometimes inserts are not included. A search with no match returns an empty list. Pass a product's link or sku to Get Brico Depôt Portugal product.

### How do I automatically search Brico Depôt Portugal products on bricodepot.pt?

Ask an AI agent connected to Reduck to run reduck/bricodepot.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/search-products

### Is there a bricodepot.pt API to search Brico Depôt Portugal products?

You do not need one. "Search Brico Depôt Portugal products" drives the real bricodepot.pt pages in a browser, so it works whether or not bricodepot.pt offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, seller, zipCode, category, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, ships_to, categories, total_pages, has_next_page, total_results.

### Do I need to be logged in to bricodepot.pt?

No. It only uses pages of bricodepot.pt that are reachable without signing in.

### Does it change anything on bricodepot.pt, or only read data?

It only reads. It looks things up on bricodepot.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricodepot.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricodepot.pt/search-products
