# Search Boscov's products

Automatically search Boscov's products on boscovs.com. Search boscovs.com by free text and get one page of results (about 30 a page), in the site's order: for each product its id, link, name, brand, price, the "Ticketed" price it is reduced from, its price range when variants differ, badge, promotion line, rating and review count. Boscov's answers some searches with a category page (for example "towel" opens Bath Towels): the results are then that category's products, and url says which page it was. An empty list means Boscov's found nothing. Prices are in US dollars. The listing shows no delivery or stock line, so those fields are null; get-product gives the product page.

- Site: boscovs.com
- Address: `reduck/boscovs.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boscovs.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boscovs.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, from 1. total_pages says how many there are.
- `zipCode` (string, optional): A US ZIP code. Boscov's listing shows no delivery place, so this does not change the results.

## Output

- `url` (string, required): The page Boscov's answered with: the search, or the category it sent the search to.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_count` (integer | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Boscov's products" do?

Search boscovs.com by free text and get one page of results (about 30 a page), in the site's order: for each product its id, link, name, brand, price, the "Ticketed" price it is reduced from, its price range when variants differ, badge, promotion line, rating and review count. Boscov's answers some searches with a category page (for example "towel" opens Bath Towels): the results are then that category's products, and url says which page it was. An empty list means Boscov's found nothing. Prices are in US dollars. The listing shows no delivery or stock line, so those fields are null; get-product gives the product page.

### How do I automatically search Boscov's products on boscovs.com?

Ask an AI agent connected to Reduck to run reduck/boscovs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boscovs.com/search-products

### Is there a boscovs.com API to search Boscov's products?

You do not need one. "Search Boscov's products" drives the real boscovs.com pages in a browser, so it works whether or not boscovs.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, currency, total_count, total_pages.

### Do I need to be logged in to boscovs.com?

No. It only uses pages of boscovs.com that are reachable without signing in.

### Does it change anything on boscovs.com, or only read data?

It only reads. It looks things up on boscovs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boscovs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boscovs.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boscovs.com/search-products
