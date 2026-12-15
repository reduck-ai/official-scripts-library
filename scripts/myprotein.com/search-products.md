# Search Myprotein products

Automatically search Myprotein products on myprotein.com. Search Myprotein UK (myprotein.com) by free text and get one page of products: id, URL, name, price and was price in GBP with the saving and discount flag as the card writes them, pictures, rating and review count, out-of-stock flag, and the flavours or colours the card offers with their own prices. Myprotein sends some known terms ("whey", "shaker") straight to a category page: the result then says which category, and the page arg has no effect. Cards show no delivery line, so delivery fields are null; get-product gives them. Built and tested through a United Kingdom address.

- Site: myprotein.com
- Address: `reduck/myprotein.com/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/myprotein.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/myprotein.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Myprotein's search box.
- `page` (integer, optional): Result page. Myprotein ignores it when it sends the query to a category page.

## Output

- `url` (string, required): The page the search landed on.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `category` (string | null, optional): The category path Myprotein sent the search to, when it sends a known term ("whey", "shaker") to a category page instead of a results page.

## FAQ

### What does "Search Myprotein products" do?

Search Myprotein UK (myprotein.com) by free text and get one page of products: id, URL, name, price and was price in GBP with the saving and discount flag as the card writes them, pictures, rating and review count, out-of-stock flag, and the flavours or colours the card offers with their own prices. Myprotein sends some known terms ("whey", "shaker") straight to a category page: the result then says which category, and the page arg has no effect. Cards show no delivery line, so delivery fields are null; get-product gives them. Built and tested through a United Kingdom address.

### How do I automatically search Myprotein products on myprotein.com?

Ask an AI agent connected to Reduck to run reduck/myprotein.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myprotein.com/search-products

### Is there a myprotein.com API to search Myprotein products?

You do not need one. "Search Myprotein products" drives the real myprotein.com pages in a browser, so it works whether or not myprotein.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, category, currency.

### Do I need to be logged in to myprotein.com?

No. It only uses pages of myprotein.com that are reachable without signing in.

### Does it change anything on myprotein.com, or only read data?

It only reads. It looks things up on myprotein.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/myprotein.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myprotein.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/myprotein.com/search-products
