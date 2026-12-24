# Search B&Q (diy.com) products

Automatically search B&Q (diy.com) products on diy.com. Search B&Q's diy.com by free text, with its sort orders, one page of results at a time. Returns the URL the search ended on, the product count the page states, whether a next page exists, and items: each product's id, URL, name, price (the lowest one, with the price text, for a product whose options have a price range), the price before a discount and the saving, the badge (for example "Offer" or "Price nailed"), whether it is sponsored, its picture, rating and review count, and its delivery and collection lines with the delivery price. zipCode sets the postcode to deliver to: the site takes full UK postcodes only. ships_to is the postcode the page names for delivery, null when it names none. B&Q can answer a search with a category page, which the script reads the same way, or with one product's page, which it returns as the only item. B&Q shows near matches for a query it does not know, so a search rarely comes back empty.

- Site: diy.com
- Address: `reduck/diy.com/search-products`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/diy.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/diy.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, about 50 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: -product.relevance (the default), product.price (price low to high), -product.price (price high to low), -product.reviews (rating high to low), product.newness (new arrivals).
- `zipCode` (string, optional): A full UK postcode to deliver to (for example SO30 4HW). Without it, the place is the one B&Q gives the browser, or none.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search B&Q (diy.com) products" do?

Search B&Q's diy.com by free text, with its sort orders, one page of results at a time. Returns the URL the search ended on, the product count the page states, whether a next page exists, and items: each product's id, URL, name, price (the lowest one, with the price text, for a product whose options have a price range), the price before a discount and the saving, the badge (for example "Offer" or "Price nailed"), whether it is sponsored, its picture, rating and review count, and its delivery and collection lines with the delivery price. zipCode sets the postcode to deliver to: the site takes full UK postcodes only. ships_to is the postcode the page names for delivery, null when it names none. B&Q can answer a search with a category page, which the script reads the same way, or with one product's page, which it returns as the only item. B&Q shows near matches for a query it does not know, so a search rarely comes back empty.

### How do I automatically search B&Q (diy.com) products on diy.com?

Ask an AI agent connected to Reduck to run reduck/diy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diy.com/search-products

### Is there a diy.com API to search B&Q (diy.com) products?

You do not need one. "Search B&Q (diy.com) products" drives the real diy.com pages in a browser, so it works whether or not diy.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to diy.com?

No. It only uses pages of diy.com that are reachable without signing in.

### Does it change anything on diy.com, or only read data?

It only reads. It looks things up on diy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/diy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diy.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/diy.com/search-products
