# Search Decathlon Spain products

Automatically search Decathlon Spain products on decathlon.es. Search Decathlon Spain (decathlon.es, Spanish site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less: a Decathlon membership, a promo code or several units), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, returns that product alone. A query with no match gives an empty list. Pass a link to Get Decathlon Spain product, which takes a postcode. Texts are in Spanish.

- Site: decathlon.es
- Address: `reduck/decathlon.es/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.es/search-products
```

## Input

- `query` (string, required): Free-text search, for example "tienda de campaña" or "balón de fútbol".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search (for example "attributes.brandId:11|ADIDAS_"). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: EUR.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results. A category page does not take the sort.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of results the site counts. Null when the site opened one product's page instead of a list: that product is then the only item.
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Spain products" do?

Search Decathlon Spain (decathlon.es, Spanish site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less: a Decathlon membership, a promo code or several units), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, returns that product alone. A query with no match gives an empty list. Pass a link to Get Decathlon Spain product, which takes a postcode. Texts are in Spanish.

### How do I automatically search Decathlon Spain products on decathlon.es?

Ask an AI agent connected to Reduck to run reduck/decathlon.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.es/search-products

### Is there a decathlon.es API to search Decathlon Spain products?

You do not need one. "Search Decathlon Spain products" drives the real decathlon.es pages in a browser, so it works whether or not decathlon.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.es?

No. It only uses pages of decathlon.es that are reachable without signing in.

### Does it change anything on decathlon.es, or only read data?

It only reads. It looks things up on decathlon.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.es/search-products
