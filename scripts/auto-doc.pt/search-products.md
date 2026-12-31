# Search AUTODOC Portugal (auto-doc.pt) car parts

Automatically search AUTODOC Portugal (auto-doc.pt) car parts on auto-doc.pt. Search the car parts of AUTODOC Portugal (auto-doc.pt) by free text (a part name, a brand, an article number, an OE number or an EAN), one page of 20 results at a time, with the site's sort by price and its brand filter. Each result gives its id and URL (which Get AUTODOC Portugal product takes), name, the line under the name, article number, brand, price in euros with VAT and its unit, the price of a set (tyres), the pack contents (wiper blades), the recommended retail price (PVPR) and discount when shown, the deposit line, the other volumes of an oil with their prices, picture, rating on a 10-point scale with its review count, condition, seller and the specifications the result lists. shipping_price is 0 when the result says delivery is free; otherwise the price is without delivery costs, which the result does not give, and it is null. The shop gives no delivery date for Portugal and no stock line on a result: delivery and availability are null, and the product page gives the stock. Returns the result count the page states, the brands to filter by and whether a next page exists. A search with no match returns an empty list; when the shop's search is down, it fails and says so. The results are not limited to the parts that fit a given car. The shop has no choice of delivery place, and shows no coupon on a result.

- Site: auto-doc.pt
- Address: `reduck/auto-doc.pt/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.pt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/search-products
```

## Input

- `query` (string, required): What to search for: a part name ("filtro de óleo"), a brand, an article number, an OE number or an EAN.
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

### What does "Search AUTODOC Portugal (auto-doc.pt) car parts" do?

Search the car parts of AUTODOC Portugal (auto-doc.pt) by free text (a part name, a brand, an article number, an OE number or an EAN), one page of 20 results at a time, with the site's sort by price and its brand filter. Each result gives its id and URL (which Get AUTODOC Portugal product takes), name, the line under the name, article number, brand, price in euros with VAT and its unit, the price of a set (tyres), the pack contents (wiper blades), the recommended retail price (PVPR) and discount when shown, the deposit line, the other volumes of an oil with their prices, picture, rating on a 10-point scale with its review count, condition, seller and the specifications the result lists. shipping_price is 0 when the result says delivery is free; otherwise the price is without delivery costs, which the result does not give, and it is null. The shop gives no delivery date for Portugal and no stock line on a result: delivery and availability are null, and the product page gives the stock. Returns the result count the page states, the brands to filter by and whether a next page exists. A search with no match returns an empty list; when the shop's search is down, it fails and says so. The results are not limited to the parts that fit a given car. The shop has no choice of delivery place, and shows no coupon on a result.

### How do I automatically search AUTODOC Portugal (auto-doc.pt) car parts on auto-doc.pt?

Ask an AI agent connected to Reduck to run reduck/auto-doc.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/search-products

### Is there a auto-doc.pt API to search AUTODOC Portugal (auto-doc.pt) car parts?

You do not need one. "Search AUTODOC Portugal (auto-doc.pt) car parts" drives the real auto-doc.pt pages in a browser, so it works whether or not auto-doc.pt offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, brands.

### What does it return?

It returns url, page, items, query, brands, currency, has_next_page, total_results.

### Do I need to be logged in to auto-doc.pt?

No. It only uses pages of auto-doc.pt that are reachable without signing in.

### Does it change anything on auto-doc.pt, or only read data?

It only reads. It looks things up on auto-doc.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.pt/search-products
