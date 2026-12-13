# Search PlayStation Direct products

Automatically search PlayStation Direct products on direct.playstation.com. Searches PlayStation Direct (direct.playstation.com, Sony's US store for consoles, accessories, games and merchandise) by free text, with the sort orders of its search page, one page of 20 results at a time. Returns the total number of results and pages, has_next_page, and for each product its code, name, link, picture, price and the regular price before a deal in USD, the deal's badge and dates, what the page shows for it (availability: its stock line, such as Currently Unavailable or Coming Soon; button_label: the label of its button, such as Add to Cart), its condition when its name states one, whether a shopper who is not signed in can add it to the cart (purchasable), whether it is a pre-order, and its release date. stock_status is the store's own code and can disagree with the page. Some searches do not show a result grid: when the search finds one product, the store opens its page, and the script returns that product with what its buy box shows; for some keywords (for example refurbished) the store opens a landing page of its own, and the script returns the products of its tiles with what each tile shows. redirect_type and redirect_url then say which page the store opened, and sort is null. The store has no filters on its search page. A search with no match returns no items.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/search-products`
- Updated: 2026-12-12 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/direct.playstation.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example dualsense.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the search page: onlineDate-desc (Most Recent, the page's default), name-asc, name-desc, price-asc (low to high), price-desc (high to low).

## Output

- `url` (string, required): The search page.
- `page` (integer, required)
- `sort` (string | null, required): The sort the store applied. Null when the store opened another page instead of its results (see redirect_type): that page has its own order.
- `items` (array, required): The results in page order. When the store opened a product page, that product only. When it opened a landing page, each product of its tiles once, in page order.
- `query` (string, required)
- `total_pages` (integer, required)
- `redirect_url` (string | null, required): The page the store opened instead of its result grid. Null when the search page showed its results.
- `has_next_page` (boolean, required): True when the store offers a page after this one.
- `redirect_type` (string | null, required): What the store opened instead of its result grid: product (the page of the one product the search found, for example vertical stand) or landing_page (a page the store keeps for the query, for example Certified Refurbished for refurbished). Null when the search page showed its results.
- `total_results` (integer, required): The number of results the store states. When it opened another page: 1 for a product page, the number of products of a landing page.

## FAQ

### What does "Search PlayStation Direct products" do?

Searches PlayStation Direct (direct.playstation.com, Sony's US store for consoles, accessories, games and merchandise) by free text, with the sort orders of its search page, one page of 20 results at a time. Returns the total number of results and pages, has_next_page, and for each product its code, name, link, picture, price and the regular price before a deal in USD, the deal's badge and dates, what the page shows for it (availability: its stock line, such as Currently Unavailable or Coming Soon; button_label: the label of its button, such as Add to Cart), its condition when its name states one, whether a shopper who is not signed in can add it to the cart (purchasable), whether it is a pre-order, and its release date. stock_status is the store's own code and can disagree with the page. Some searches do not show a result grid: when the search finds one product, the store opens its page, and the script returns that product with what its buy box shows; for some keywords (for example refurbished) the store opens a landing page of its own, and the script returns the products of its tiles with what each tile shows. redirect_type and redirect_url then say which page the store opened, and sort is null. The store has no filters on its search page. A search with no match returns no items.

### How do I automatically search PlayStation Direct products on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/search-products

### Is there a direct.playstation.com API to search PlayStation Direct products?

You do not need one. "Search PlayStation Direct products" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, total_pages, redirect_url, has_next_page, redirect_type, total_results.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It only reads. It looks things up on direct.playstation.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/search-products
