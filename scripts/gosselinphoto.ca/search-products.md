# Search Gosselin Photo products

Automatically search Gosselin Photo products on gosselinphoto.ca. Search the products of Gosselin Photo (gosselinphoto.ca, Canada), 24 a page: each product's name, brand, URL, picture, price in CAD, price before a discount when the card shows one, and stock line as the site writes it (in French). Optional: the page, a sort, brands and a price range, as the site's filters offer them. Returns the total count, the brands and other filters with their counts, and the sorts the site offers. An empty list means the site found no product.

- Site: gosselinphoto.ca
- Address: `reduck/gosselinphoto.ca/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gosselinphoto.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/search-products
```

## Input

- `query` (string, required): The words to search for.
- `page` (integer, optional): 0 for the first page of 24 products.
- `sort` (string, optional): A sort from sorts of an earlier call, such as "ec_promo_price asc" (cheapest first) or "ec_promo_price desc". Omit for relevance.
- `brands` (array, optional): Brands, as values of the ec_brand filter of an earlier call (for example SONY, CANON).
- `max_price` (number, optional): Highest price in CAD.
- `min_price` (number, optional): Lowest price in CAD.

## Output

- `url` (string, required)
- `items` (array, required)
- `total` (integer, required)
- `page` (integer, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `total_pages` (integer, optional)

## FAQ

### What does "Search Gosselin Photo products" do?

Search the products of Gosselin Photo (gosselinphoto.ca, Canada), 24 a page: each product's name, brand, URL, picture, price in CAD, price before a discount when the card shows one, and stock line as the site writes it (in French). Optional: the page, a sort, brands and a price range, as the site's filters offer them. Returns the total count, the brands and other filters with their counts, and the sorts the site offers. An empty list means the site found no product.

### How do I automatically search Gosselin Photo products on gosselinphoto.ca?

Ask an AI agent connected to Reduck to run reduck/gosselinphoto.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/search-products

### Is there a gosselinphoto.ca API to search Gosselin Photo products?

You do not need one. "Search Gosselin Photo products" drives the real gosselinphoto.ca pages in a browser, so it works whether or not gosselinphoto.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brands, max_price, min_price.

### What does it return?

It returns url, page, items, sorts, total, filters, currency, total_pages.

### Do I need to be logged in to gosselinphoto.ca?

No. It only uses pages of gosselinphoto.ca that are reachable without signing in.

### Does it change anything on gosselinphoto.ca, or only read data?

It only reads. It looks things up on gosselinphoto.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gosselinphoto.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gosselinphoto.ca/search-products
