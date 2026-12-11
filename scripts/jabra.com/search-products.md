# Search Jabra US products

Automatically search Jabra US products on jabra.com. Search the products of Jabra's US store (www.jabra.com) by free text, as its search page does, one page of 5 results at a time in the site's order. Returns the number of products the site counts, whether a next page exists, and for each result its type (a product family, a group or a single product), its family id, name, selling point, summary, features, pictures, product page URL and support page URL. The search page shows no prices and offers no filter or sort: List Jabra US deals gives the prices of the families on sale. Nothing found: items empty and total 0. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: jabra.com
- Address: `reduck/jabra.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jabra.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jabra.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. evolve2 or speakerphone.
- `page` (integer, optional): Result page, 5 results a page as the site shows them. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Jabra US products" do?

Search the products of Jabra's US store (www.jabra.com) by free text, as its search page does, one page of 5 results at a time in the site's order. Returns the number of products the site counts, whether a next page exists, and for each result its type (a product family, a group or a single product), its family id, name, selling point, summary, features, pictures, product page URL and support page URL. The search page shows no prices and offers no filter or sort: List Jabra US deals gives the prices of the families on sale. Nothing found: items empty and total 0. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically search Jabra US products on jabra.com?

Ask an AI agent connected to Reduck to run reduck/jabra.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/search-products

### Is there a jabra.com API to search Jabra US products?

You do not need one. "Search Jabra US products" drives the real jabra.com pages in a browser, so it works whether or not jabra.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, total, has_next_page.

### Do I need to be logged in to jabra.com?

No. It only uses pages of jabra.com that are reachable without signing in.

### Does it change anything on jabra.com, or only read data?

It only reads. It looks things up on jabra.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jabra.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jabra.com/search-products
