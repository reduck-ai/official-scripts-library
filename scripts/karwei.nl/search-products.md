# Search Karwei products

Automatically search Karwei products on karwei.nl. Search the Karwei (karwei.nl) DIY store by free text and return the first page of results: each product's id, name, URL, price in euros (with "vanaf" for made-to-measure products), the Club Karwei loyalty price, discount badge and offer end when shown, badges, sponsored flag, picture, rating and review count, plus the result count the page states. When Karwei answers a search with a category page (for example "boormachine" opens Boormachines), the products of that page are returned and its URL is given. An empty list means Karwei found nothing.

- Site: karwei.nl
- Address: `reduck/karwei.nl/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/karwei.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/karwei.nl/search-products
```

## Input

- `query` (string, required): Free-text search query, in Dutch for best results (for example "accuboormachine").

## Output

- `url` (string, required): The page the search ended on: the search page, or the category page Karwei sent the search to.
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Karwei products" do?

Search the Karwei (karwei.nl) DIY store by free text and return the first page of results: each product's id, name, URL, price in euros (with "vanaf" for made-to-measure products), the Club Karwei loyalty price, discount badge and offer end when shown, badges, sponsored flag, picture, rating and review count, plus the result count the page states. When Karwei answers a search with a category page (for example "boormachine" opens Boormachines), the products of that page are returned and its URL is given. An empty list means Karwei found nothing.

### How do I automatically search Karwei products on karwei.nl?

Ask an AI agent connected to Reduck to run reduck/karwei.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/karwei.nl/search-products

### Is there a karwei.nl API to search Karwei products?

You do not need one. "Search Karwei products" drives the real karwei.nl pages in a browser, so it works whether or not karwei.nl offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, currency, total_results.

### Do I need to be logged in to karwei.nl?

No. It only uses pages of karwei.nl that are reachable without signing in.

### Does it change anything on karwei.nl, or only read data?

It only reads. It looks things up on karwei.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/karwei.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/karwei.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/karwei.nl/search-products
