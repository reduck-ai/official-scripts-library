# Search Cartier products

Automatically search Cartier products on cartier.com. Search the products of Cartier (jewelry, watches, bags, eyewear, fragrances) by free text, in the store of a country, with the site's sort orders and, for the US and Canada, its filters. Returns one page of results: total_results, has_next_page and items, each with its reference, name, material line, price, currency, pictures, badges and link. A product sold in several sizes at different prices gives its lowest price in price and its highest in price_max. Price is null for products whose price is on request. Cards show no stock, delivery or rating: Get Cartier product gives the stock and the delivery line. A search for a whole category, such as "watch", opens the page of that category in the US, and returns its products. No match returns an empty list. A country without a store on cartier.com is refused.

- Site: cartier.com
- Address: `reduck/cartier.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cartier.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cartier.com/search-products
```

## Input

- `query` (string, required): Free-text search, or a product reference.
- `page` (integer, optional): Page of results.
- `sort` (string, optional): Sort order of the site. Default: the order of the search.
- `limit` (integer, optional): Products per page.
- `country` (string, optional): Country to deliver to, as a code: it opens the Cartier store of that country, with its prices and currency. Any country of the site's picker that has its store on cartier.com (US, CA, GB, FR, DE, IT, ES, CH, JP, AE, AU...). Pages are in English, except JP and RU.
- `refinements` (array, optional): Filters, each as group:value, taken from refinements of an earlier search, for example collection:LOVE or isSellable:Available (available online). Values of one group are alternatives. US and CA only.

## Output

- `url` (string, required): The page read. A search for a whole category ("watch") opens the page of that category.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required): Filters the page offers. Empty outside the US and Canada.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Cartier products" do?

Search the products of Cartier (jewelry, watches, bags, eyewear, fragrances) by free text, in the store of a country, with the site's sort orders and, for the US and Canada, its filters. Returns one page of results: total_results, has_next_page and items, each with its reference, name, material line, price, currency, pictures, badges and link. A product sold in several sizes at different prices gives its lowest price in price and its highest in price_max. Price is null for products whose price is on request. Cards show no stock, delivery or rating: Get Cartier product gives the stock and the delivery line. A search for a whole category, such as "watch", opens the page of that category in the US, and returns its products. No match returns an empty list. A country without a store on cartier.com is refused.

### How do I automatically search Cartier products on cartier.com?

Ask an AI agent connected to Reduck to run reduck/cartier.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cartier.com/search-products

### Is there a cartier.com API to search Cartier products?

You do not need one. "Search Cartier products" drives the real cartier.com pages in a browser, so it works whether or not cartier.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, refinements.

### What does it return?

It returns url, page, items, query, refinements, has_next_page, total_results.

### Do I need to be logged in to cartier.com?

No. It only uses pages of cartier.com that are reachable without signing in.

### Does it change anything on cartier.com, or only read data?

It only reads. It looks things up on cartier.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cartier.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cartier.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cartier.com/search-products
