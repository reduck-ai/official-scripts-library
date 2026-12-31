# Search Chedraui products

Automatically search Chedraui products on chedraui.com.mx. Search the products of chedraui.com.mx (Mexico), one page at a time: each product's id, URL, name, brand, price and price before a discount in Mexican pesos, coupon (what to do to pay less, such as two for a set price), unit of sale, pictures, seller, promotions, stock flag and category. Optional: a sort as the site offers it, filters as the site's facets (department, brand, promotion), a postal code for the prices of that area, a page and a page size. With a postal code, the site sorts by its national price, so the prices of the area can be slightly out of order. An empty list means the site found nothing. Returns the total count of matches.

- Site: chedraui.com.mx
- Address: `reduck/chedraui.com.mx/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chedraui.com.mx/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box.
- `page` (integer, optional): The page of results, from 1.
- `sort` (string, optional): The order of the results, as the site's sort menu offers it.
- `limit` (integer, optional): Products per page.
- `filters` (array, optional): Facets as key/value, the site's filters: category-1/supermercado, brand/lala, promotion/si (products on promotion).
- `zipCode` (string, optional): A Mexican postal code: prices and stock for that area, as the site's address picker sets them.

## Output

- `items` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `page` (integer, optional)
- `ships_to` (string | null, optional)

## FAQ

### What does "Search Chedraui products" do?

Search the products of chedraui.com.mx (Mexico), one page at a time: each product's id, URL, name, brand, price and price before a discount in Mexican pesos, coupon (what to do to pay less, such as two for a set price), unit of sale, pictures, seller, promotions, stock flag and category. Optional: a sort as the site offers it, filters as the site's facets (department, brand, promotion), a postal code for the prices of that area, a page and a page size. With a postal code, the site sorts by its national price, so the prices of the area can be slightly out of order. An empty list means the site found nothing. Returns the total count of matches.

### How do I automatically search Chedraui products on chedraui.com.mx?

Ask an AI agent connected to Reduck to run reduck/chedraui.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/search-products

### Is there a chedraui.com.mx API to search Chedraui products?

You do not need one. "Search Chedraui products" drives the real chedraui.com.mx pages in a browser, so it works whether or not chedraui.com.mx offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns page, items, total, currency, ships_to.

### Do I need to be logged in to chedraui.com.mx?

No. It only uses pages of chedraui.com.mx that are reachable without signing in.

### Does it change anything on chedraui.com.mx, or only read data?

It only reads. It looks things up on chedraui.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chedraui.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chedraui.com.mx/search-products
