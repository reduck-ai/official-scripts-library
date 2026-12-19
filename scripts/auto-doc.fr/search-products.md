# Search AUTODOC France (auto-doc.fr) car parts

Automatically search AUTODOC France (auto-doc.fr) car parts on auto-doc.fr. Search the car parts of AUTODOC France (auto-doc.fr) by free text (a part name, a brand, an article or OE number), one page of 20 results at a time. Each result gives its id and URL (which Get AUTODOC France product takes), name, the line under the name, article number, brand, price in euros with VAT, the recommended retail price (PVC) and discount when shown, picture, rating on the site's 10-point scale with its review count, the delivery date line, condition, seller and the specifications the card lists. Shipping is never shown on a result (prices are without delivery costs), so shipping_price is null. Returns the result count the page states and whether a next page exists. A search with no match returns an empty list. When the site refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: auto-doc.fr
- Address: `reduck/auto-doc.fr/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/search-products
```

## Input

- `query` (string, required): What to search for: a part name ("plaquette de frein"), a brand, an article or OE number.
- `page` (integer, optional): Page of results, 20 per page.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional): The count the page states in its heading.

## FAQ

### What does "Search AUTODOC France (auto-doc.fr) car parts" do?

Search the car parts of AUTODOC France (auto-doc.fr) by free text (a part name, a brand, an article or OE number), one page of 20 results at a time. Each result gives its id and URL (which Get AUTODOC France product takes), name, the line under the name, article number, brand, price in euros with VAT, the recommended retail price (PVC) and discount when shown, picture, rating on the site's 10-point scale with its review count, the delivery date line, condition, seller and the specifications the card lists. Shipping is never shown on a result (prices are without delivery costs), so shipping_price is null. Returns the result count the page states and whether a next page exists. A search with no match returns an empty list. When the site refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search AUTODOC France (auto-doc.fr) car parts on auto-doc.fr?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/search-products

### Is there a auto-doc.fr API to search AUTODOC France (auto-doc.fr) car parts?

You do not need one. "Search AUTODOC France (auto-doc.fr) car parts" drives the real auto-doc.fr pages in a browser, so it works whether or not auto-doc.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to auto-doc.fr?

No. It only uses pages of auto-doc.fr that are reachable without signing in.

### Does it change anything on auto-doc.fr, or only read data?

It only reads. It looks things up on auto-doc.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.fr/search-products
