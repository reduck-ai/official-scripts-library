# Search the MSI US store

Automatically search the MSI US store on msi.com. Search the products of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) by free-text query, with the store's sort and page size (12 to 60), one page at a time. Returns in items each product's id, title, URL, image, price and regular price with the text the page shows, the deal label, and whether it can be added to the cart now or only offers Notify me; plus the total count and next_page. The store's search offers no other filter. A query with no match returns items empty.

- Site: msi.com
- Address: `reduck/msi.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/msi.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/msi.com/search-products
```

## Input

- `query` (string, required): Words to search for, for example monitor or Katana 15.
- `page` (integer, optional): Page number, from 1; next_page of an earlier call.
- `sort` (string, optional): The store's sort: default, name_asc, name_desc, price_asc, price_desc, rating_desc, rating_asc, model_asc, model_desc.
- `page_size` (integer, optional): Products per page, as the store offers: 12, 24, 36, 48 or 60.

## Output

- `url` (string, required)
- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `total` (integer | null, optional)
- `next_page` (integer | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search the MSI US store" do?

Search the products of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) by free-text query, with the store's sort and page size (12 to 60), one page at a time. Returns in items each product's id, title, URL, image, price and regular price with the text the page shows, the deal label, and whether it can be added to the cart now or only offers Notify me; plus the total count and next_page. The store's search offers no other filter. A query with no match returns items empty.

### How do I automatically search the MSI US store on msi.com?

Ask an AI agent connected to Reduck to run reduck/msi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/search-products

### Is there a msi.com API to search the MSI US store?

You do not need one. "Search the MSI US store" drives the real msi.com pages in a browser, so it works whether or not msi.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, page_size.

### What does it return?

It returns url, page, items, query, total, next_page, total_pages.

### Do I need to be logged in to msi.com?

No. It only uses pages of msi.com that are reachable without signing in.

### Does it change anything on msi.com, or only read data?

It only reads. It looks things up on msi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/msi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/msi.com/search-products
