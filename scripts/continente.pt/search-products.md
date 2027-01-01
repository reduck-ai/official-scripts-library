# Search Continente products

Automatically search Continente products on continente.pt. Search the products of Continente Online (continente.pt), Portugal's supermarket, with the site's sorts and paging. Each item has its id, link, name, brand, price in euros, the price before a discount and its label (PVPR) when the card shows one, the price per unit, the pack size, the promotion badge, coupon (a discount with a condition, not in the price), the bottle deposit paid on top of the price, the free delivery line, whether it is sponsored, its picture and the "Indisponível" line when it is unavailable. zipCode sets the Portuguese postcode of the home delivery: the products and their stock change with it, and a postcode with no delivery is refused. ships_to names the place, the site's default one without zipCode. Pass next_cursor back as cursor for the next page; it is null on the last page. An empty list means the site found no product.

- Site: continente.pt
- Address: `reduck/continente.pt/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/continente.pt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/continente.pt/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box.
- `sort` (string, optional): The site's sort: relevance, price (lowest or highest first), price per unit, or name (A to Z, Z to A).
- `limit` (integer, optional): How many products to read from cursor on. The site gives 35 at most in one page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `zipCode` (string, optional): A Portuguese postcode for home delivery, with its 7 digits (4000-322). Without it, the site's default place: ships_to names it.

## Output

- `items` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)
- `query` (string, optional)
- `ships_to` (string | null, optional)

## FAQ

### What does "Search Continente products" do?

Search the products of Continente Online (continente.pt), Portugal's supermarket, with the site's sorts and paging. Each item has its id, link, name, brand, price in euros, the price before a discount and its label (PVPR) when the card shows one, the price per unit, the pack size, the promotion badge, coupon (a discount with a condition, not in the price), the bottle deposit paid on top of the price, the free delivery line, whether it is sponsored, its picture and the "Indisponível" line when it is unavailable. zipCode sets the Portuguese postcode of the home delivery: the products and their stock change with it, and a postcode with no delivery is refused. ships_to names the place, the site's default one without zipCode. Pass next_cursor back as cursor for the next page; it is null on the last page. An empty list means the site found no product.

### How do I automatically search Continente products on continente.pt?

Ask an AI agent connected to Reduck to run reduck/continente.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/continente.pt/search-products

### Is there a continente.pt API to search Continente products?

You do not need one. "Search Continente products" drives the real continente.pt pages in a browser, so it works whether or not continente.pt offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, cursor, zipCode.

### What does it return?

It returns items, query, currency, ships_to, next_cursor, total_results.

### Do I need to be logged in to continente.pt?

No. It only uses pages of continente.pt that are reachable without signing in.

### Does it change anything on continente.pt, or only read data?

It only reads. It looks things up on continente.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/continente.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/continente.pt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/continente.pt/search-products
