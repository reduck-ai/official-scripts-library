# Search AUTODOC Italy (auto-doc.it) car parts

Automatically search AUTODOC Italy (auto-doc.it) car parts on auto-doc.it. Search the car parts of AUTODOC Italy (auto-doc.it) by free text (a part name, a brand, an article number, an OE number or an EAN), one page of 20 results at a time, with the site's sort by price and its brand filter. Each result gives its id and URL (which Get AUTODOC Italy product takes), name, the line under the name, article number, brand, price in euros with VAT, the recommended retail price (PVC) and discount when shown, picture, rating on a 10-point scale with its review count, the delivery date line, condition, seller and the specifications the result lists. shipping_price is 0 when the result says delivery is free, as for some marketplace sellers; otherwise the price is without delivery costs, which the result does not give, and it is null. Products out of stock come last, with a price but no delivery line. Returns the result count the page states, the brands to filter by and whether a next page exists. A search with no match returns an empty list. The results are not limited to the parts that fit a given car. The shop has no choice of delivery place.

- Site: auto-doc.it
- Address: `reduck/auto-doc.it/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.it/search-products
```

## Input

- `query` (string, required): What to search for: a part name ("pastiglie freno"), a brand, an article number, an OE number or an EAN.
- `page` (integer, optional): Page of results, 20 per page. Past the last page, the site shows its last page: the page of the output says which one was read.
- `sort` (string, optional): The site's sort by price, ascending or descending. Leave it out for the site's recommended order.
- `limit` (integer, optional): The most results to return from the page.
- `brands` (array, optional): Keep these brands only, by their ids from brands in the output of a search.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `brands` (array, optional)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional): The count the page states in its heading. The site stops counting at 10000.

## FAQ

### What does "Search AUTODOC Italy (auto-doc.it) car parts" do?

Search the car parts of AUTODOC Italy (auto-doc.it) by free text (a part name, a brand, an article number, an OE number or an EAN), one page of 20 results at a time, with the site's sort by price and its brand filter. Each result gives its id and URL (which Get AUTODOC Italy product takes), name, the line under the name, article number, brand, price in euros with VAT, the recommended retail price (PVC) and discount when shown, picture, rating on a 10-point scale with its review count, the delivery date line, condition, seller and the specifications the result lists. shipping_price is 0 when the result says delivery is free, as for some marketplace sellers; otherwise the price is without delivery costs, which the result does not give, and it is null. Products out of stock come last, with a price but no delivery line. Returns the result count the page states, the brands to filter by and whether a next page exists. A search with no match returns an empty list. The results are not limited to the parts that fit a given car. The shop has no choice of delivery place.

### How do I automatically search AUTODOC Italy (auto-doc.it) car parts on auto-doc.it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.it/search-products

### Is there a auto-doc.it API to search AUTODOC Italy (auto-doc.it) car parts?

You do not need one. "Search AUTODOC Italy (auto-doc.it) car parts" drives the real auto-doc.it pages in a browser, so it works whether or not auto-doc.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, brands.

### What does it return?

It returns url, page, items, query, brands, currency, has_next_page, total_results.

### Do I need to be logged in to auto-doc.it?

No. It only uses pages of auto-doc.it that are reachable without signing in.

### Does it change anything on auto-doc.it, or only read data?

It only reads. It looks things up on auto-doc.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.it/search-products
