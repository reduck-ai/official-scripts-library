# Search Galaxus France products

Automatically search Galaxus France products on galaxus.fr. Search Galaxus France (galaxus.fr) by free-text query, with the site's sort orders, a price range and the filters it offers for the search (category, brand, sold by Galaxus, in stock, rating and the product's own attributes). Returns one page of up to 60 products: product id, link, name, brand, category, price and struck-through price in euros, discount, badges, rating, review count, availability icon, the kind of offer shown (Galaxus, a marketplace seller, or a used and checked item) and pictures, plus the total count, has_next_page and the filter values with the filter string to pass back. Galaxus sends some queries (a category word or a brand) to a category or brand page: then redirect_url gives that page, and the results are its products with the same filters, sort and page. A query with no exact match can still return products the site finds close to it. A card names no marketplace seller and no delivery date. Texts are in French.

- Site: galaxus.fr
- Address: `reduck/galaxus.fr/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/search-products
```

## Input

- `query` (string, required): Free-text search, in French or any word the shop knows (a model, a brand, an EAN).
- `page` (integer, optional): Result page, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance, price_asc (cheapest first), price_desc, rating, delivery_date (earliest delivery first), bestseller, newest (new on Galaxus), discount.
- `filters` (array, optional): Filters from facets, each as the filter of a value, for example "pt=26" (category), "bra=457" (brand), "off=Retail" (sold by Galaxus), "off=InStock" or "rating=3.75:5.0". Values of one filter are alternatives; different filters all apply.
- `price_max` (number, optional): Highest price in euros.
- `price_min` (number, optional): Lowest price in euros.

## Output

- `url` (string, required): The search page with these filters and this sort.
- `page` (integer, required)
- `items` (array, required): Up to 60 products, in the site's order.
- `query` (string, required)
- `facets` (array, required): The filters the site offers for this search. Pass the filter of a value back in filters.
- `currency` (string, required): EUR, the currency of every price.
- `redirect_url` (string | null, required): Set when Galaxus opened one of its category or brand pages for this query instead of a search. The results are then the products of that page, with the same filters, sort and page.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Galaxus France products" do?

Search Galaxus France (galaxus.fr) by free-text query, with the site's sort orders, a price range and the filters it offers for the search (category, brand, sold by Galaxus, in stock, rating and the product's own attributes). Returns one page of up to 60 products: product id, link, name, brand, category, price and struck-through price in euros, discount, badges, rating, review count, availability icon, the kind of offer shown (Galaxus, a marketplace seller, or a used and checked item) and pictures, plus the total count, has_next_page and the filter values with the filter string to pass back. Galaxus sends some queries (a category word or a brand) to a category or brand page: then redirect_url gives that page, and the results are its products with the same filters, sort and page. A query with no exact match can still return products the site finds close to it. A card names no marketplace seller and no delivery date. Texts are in French.

### How do I automatically search Galaxus France products on galaxus.fr?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/search-products

### Is there a galaxus.fr API to search Galaxus France products?

You do not need one. "Search Galaxus France products" drives the real galaxus.fr pages in a browser, so it works whether or not galaxus.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, facets, currency, redirect_url, has_next_page, total_results.

### Do I need to be logged in to galaxus.fr?

No. It only uses pages of galaxus.fr that are reachable without signing in.

### Does it change anything on galaxus.fr, or only read data?

It only reads. It looks things up on galaxus.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.fr/search-products
