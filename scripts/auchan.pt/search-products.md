# Search Auchan Portugal products

Automatically search Auchan Portugal products on auchan.pt. Search the products of Auchan Portugal (auchan.pt) by keyword or EAN, one page of results at a time, with the site's sort orders and filters: category, price range, brand, and the products on promotion. For each product: its id (to pass to Get an Auchan Portugal product), name, brand, link, picture, price in euros, price before the discount and discount badge when shown, bottle deposit, price per unit, promotions (for example "-15% NO CARRINHO"), whether it can be added to the cart, rating and review count. Also returns the total number of results and the filters the site offers for this search. Pass a Portuguese postcode as zipCode to search the catalogue and prices of the store that delivers there; ships_to then names that store. For some words the site opens one of its sections (for example Brinquedos) instead of results: its products are returned, and title and url say which. A search with no match, and a page past the last one, return an empty list. A postcode Auchan does not deliver to fails with a message that says so.

- Site: auchan.pt
- Address: `reduck/auchan.pt/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auchan.pt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auchan.pt/search-products
```

## Input

- `query` (string, required): The words to search, or an EAN.
- `page` (integer, optional): Results page, from 1. has_next_page says when to stop.
- `sort` (string, optional): The site's sort order; its default is popular (Mais Populares). The site applies its price orders loosely: a page sorted by price can hold prices out of order.
- `limit` (integer, optional): Products per page. Keep it the same from one page to the next.
- `zipCode` (string, optional): A Portuguese postcode of 7 digits, such as 4000-322, for home delivery. The results are then those of the store that delivers there.
- `category` (string, optional): A category id, from the category group of refinements (for example tvs).
- `price_max` (number, optional): Highest price, in euros.
- `price_min` (number, optional): Lowest price, in euros.
- `refinements` (array, optional): Other filters, as the values that with_refinements gives: brand:SAMSUNG, or promoInStores:on for products on promotion (Poupança). Several values of one group are alternatives.
- `with_refinements` (boolean, optional): True to also return the filters the site offers for this search. The list can hold hundreds of brands.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `title` (string | null, required): The heading of the page. Null when nothing matches.
- `ships_to` (string | null, required): The place the header names once a postcode is set ("Entrega Em Casa Auchan Maia"). Null without a postcode.
- `refinements` (array | null, required): The filters the site offers for this search. Null unless with_refinements is true.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page shows; 0 when it says nothing matches, null on a page past the last one.

## FAQ

### What does "Search Auchan Portugal products" do?

Search the products of Auchan Portugal (auchan.pt) by keyword or EAN, one page of results at a time, with the site's sort orders and filters: category, price range, brand, and the products on promotion. For each product: its id (to pass to Get an Auchan Portugal product), name, brand, link, picture, price in euros, price before the discount and discount badge when shown, bottle deposit, price per unit, promotions (for example "-15% NO CARRINHO"), whether it can be added to the cart, rating and review count. Also returns the total number of results and the filters the site offers for this search. Pass a Portuguese postcode as zipCode to search the catalogue and prices of the store that delivers there; ships_to then names that store. For some words the site opens one of its sections (for example Brinquedos) instead of results: its products are returned, and title and url say which. A search with no match, and a page past the last one, return an empty list. A postcode Auchan does not deliver to fails with a message that says so.

### How do I automatically search Auchan Portugal products on auchan.pt?

Ask an AI agent connected to Reduck to run reduck/auchan.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.pt/search-products

### Is there a auchan.pt API to search Auchan Portugal products?

You do not need one. "Search Auchan Portugal products" drives the real auchan.pt pages in a browser, so it works whether or not auchan.pt offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, category, price_max, price_min, refinements, with_refinements.

### What does it return?

It returns url, page, items, query, title, ships_to, refinements, has_next_page, total_results.

### Do I need to be logged in to auchan.pt?

No. It only uses pages of auchan.pt that are reachable without signing in.

### Does it change anything on auchan.pt, or only read data?

It only reads. It looks things up on auchan.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auchan.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.pt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auchan.pt/search-products
