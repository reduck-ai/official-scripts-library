# Search Epson US products

Automatically search Epson US products on epson.com. Search the products of the Epson US store (epson.com) by free text, with the store's sort orders and the filters of its left column (product type, price range, availability and the attributes of each product type), whose values each answer returns in filters. Returns one page of up to 30 products: SKU, title, URL, image, price and price before a discount with their labels as the page writes them, the promotion and its dated details, badge, rating and review count, plus the number of products found and has_next_page; pass page for the next ones. A query with no match returns an empty items list. A filter the page does not offer for this query is refused, not ignored.

- Site: epson.com
- Address: `reduck/epson.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epson.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epson.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example photo paper or ET-2800.
- `page` (integer, optional): Result page, 1 for the first; the store shows 30 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the store: relevance (default), price-asc (lowest first), price-desc (highest first), highestDiscount, topRated, featured, newest.
- `refinements` (array, optional): Filters of the left column, each as the value field of filters in an earlier answer for the same query, for example productType:PRINTER or inStockFlag:true. All apply together.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters of the left column for this search.
- `currency` (string, required): ISO 4217 code of every price: USD.
- `has_next_page` (boolean, required)
- `sort` (string | null, optional): The sort order the page applied.
- `total_results` (integer | null, optional): Number of products that match, all pages; null when the page states none.

## FAQ

### What does "Search Epson US products" do?

Search the products of the Epson US store (epson.com) by free text, with the store's sort orders and the filters of its left column (product type, price range, availability and the attributes of each product type), whose values each answer returns in filters. Returns one page of up to 30 products: SKU, title, URL, image, price and price before a discount with their labels as the page writes them, the promotion and its dated details, badge, rating and review count, plus the number of products found and has_next_page; pass page for the next ones. A query with no match returns an empty items list. A filter the page does not offer for this query is refused, not ignored.

### How do I automatically search Epson US products on epson.com?

Ask an AI agent connected to Reduck to run reduck/epson.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/search-products

### Is there a epson.com API to search Epson US products?

You do not need one. "Search Epson US products" drives the real epson.com pages in a browser, so it works whether or not epson.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, refinements.

### What does it return?

It returns url, page, sort, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to epson.com?

No. It only uses pages of epson.com that are reachable without signing in.

### Does it change anything on epson.com, or only read data?

It only reads. It looks things up on epson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epson.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epson.com/search-products
