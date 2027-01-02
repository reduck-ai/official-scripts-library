# Search Columbia products

Automatically search Columbia products on columbia.com. Search Columbia Sportswear's US store (columbia.com) by free text, with the store's own sorts and filters. Returns one page of products: id, name, link, price, the highest price when colours differ in price (price_max), the price before the discount (list_price), rating, badges, picture and the colours on the card with their sizes and prices. refinements lists the filters the store offers for this search, with the values to pass back as refinements. For some searches (for example "fleece jacket") the store opens one of its category pages: the products are then those of that page, and url is its address. When nothing matches, items is empty. A search that the store answers with a page of another kind (for example "gift card") fails, and the error gives that page. The search can leave out a colour that is nearly sold out, so price_max can be under the dearest colour: Get Columbia product lists them all. Cards show no stock, delivery or promotion message: Get Columbia product gives them. Prices are in US dollars. The store has no place to set: prices are for the whole country.

- Site: columbia.com
- Address: `reduck/columbia.com/search-products`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/columbia.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/columbia.com/search-products
```

## Input

- `query` (string, required): Free-text search query, or a product id such as 1476671.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): The store's sort orders: featured-new (Featured, the default), newest, price-high-to-low, price-low-to-high, top-rated.
- `limit` (integer, optional): Products per page. Keep it the same from one page to the next.
- `refinements` (array, optional): Filters, each as group:value, for example "price:Under $50" or "c_productType:Fleece", taken from the value of an option in refinements of an earlier call. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required): The page the store opened for the search.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Columbia products" do?

Search Columbia Sportswear's US store (columbia.com) by free text, with the store's own sorts and filters. Returns one page of products: id, name, link, price, the highest price when colours differ in price (price_max), the price before the discount (list_price), rating, badges, picture and the colours on the card with their sizes and prices. refinements lists the filters the store offers for this search, with the values to pass back as refinements. For some searches (for example "fleece jacket") the store opens one of its category pages: the products are then those of that page, and url is its address. When nothing matches, items is empty. A search that the store answers with a page of another kind (for example "gift card") fails, and the error gives that page. The search can leave out a colour that is nearly sold out, so price_max can be under the dearest colour: Get Columbia product lists them all. Cards show no stock, delivery or promotion message: Get Columbia product gives them. Prices are in US dollars. The store has no place to set: prices are for the whole country.

### How do I automatically search Columbia products on columbia.com?

Ask an AI agent connected to Reduck to run reduck/columbia.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/columbia.com/search-products

### Is there a columbia.com API to search Columbia products?

You do not need one. "Search Columbia products" drives the real columbia.com pages in a browser, so it works whether or not columbia.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, refinements.

### What does it return?

It returns url, page, items, query, refinements, has_next_page, total_results.

### Do I need to be logged in to columbia.com?

No. It only uses pages of columbia.com that are reachable without signing in.

### Does it change anything on columbia.com, or only read data?

It only reads. It looks things up on columbia.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/columbia.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/columbia.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/columbia.com/search-products
