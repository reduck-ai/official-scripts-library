# Search Veepee products

Automatically search Veepee products on veepee.fr. Search veepee.fr private sales by keyword, 50 products per page: each product's id, sale id, link, brand, name, price, retail price and discount in euros, and image, along with the result count and page count. Needs a signed-in Veepee member.

- Site: veepee.fr
- Address: `reduck/veepee.fr/search-products`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/veepee.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/veepee.fr/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in Veepee's search box (a brand or a product, e.g. "nike").
- `page` (integer, optional): Results page, from 1; 50 products per page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Veepee products" do?

Search veepee.fr private sales by keyword, 50 products per page: each product's id, sale id, link, brand, name, price, retail price and discount in euros, and image, along with the result count and page count. Needs a signed-in Veepee member.

### How do I automatically search Veepee products on veepee.fr?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/search-products

### Is there a veepee.fr API to search Veepee products?

You do not need one. "Search Veepee products" drives the real veepee.fr pages in a browser, so it works whether or not veepee.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to veepee.fr?

Yes. It acts as you on veepee.fr: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for veepee.fr.

### Does it change anything on veepee.fr, or only read data?

It only reads. It looks things up on veepee.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/veepee.fr/search-products
