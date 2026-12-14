# Search Shure USA products

Automatically search Shure USA products on shure.com. Search the products of the Shure US site (shure.com/en-US) with its own search page, kept to its Product results, with the category and discontinued filters of the page and a page size. Each item has its id, title, URL, category, description, image and whether it is discontinued. The search page shows no prices: get-product gives the price of one product.

- Site: shure.com
- Address: `reduck/shure.com/search-products`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shure.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shure.com/search-products
```

## Input

- `limit` (integer, required): How many products to return, from 1 to 100: the page size of the search page (12 on the site).
- `query` (string, required): The words to search for, for example sm58.
- `category` (string, optional): Keep only the products of this category of the Category filter of the search page, for example microphones, wireless-systems, headphones, earphones, accessories.
- `discontinued` (boolean, optional): true keeps only discontinued products, false only current ones. Omit it to keep both.

## Output

- `url` (string, required): The search page read.
- `count` (integer, required): The number of items returned.
- `items` (array, required): The products, in the order of the page.
- `query` (string, required): The query searched.
- `total_count` (integer, required): The number of products the search finds, as the page counts them.

## FAQ

### What does "Search Shure USA products" do?

Search the products of the Shure US site (shure.com/en-US) with its own search page, kept to its Product results, with the category and discontinued filters of the page and a page size. Each item has its id, title, URL, category, description, image and whether it is discontinued. The search page shows no prices: get-product gives the price of one product.

### How do I automatically search Shure USA products on shure.com?

Ask an AI agent connected to Reduck to run reduck/shure.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/search-products

### Is there a shure.com API to search Shure USA products?

You do not need one. "Search Shure USA products" drives the real shure.com pages in a browser, so it works whether or not shure.com offers an API for this.

### What information do I need to provide?

Required: query, limit. Optional: category, discontinued.

### What does it return?

It returns url, count, items, query, total_count.

### Do I need to be logged in to shure.com?

No. It only uses pages of shure.com that are reachable without signing in.

### Does it change anything on shure.com, or only read data?

It only reads. It looks things up on shure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shure.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shure.com/search-products
