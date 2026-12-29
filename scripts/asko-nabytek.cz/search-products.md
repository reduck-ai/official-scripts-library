# Search ASKO - NÁBYTEK products

Automatically search ASKO - NÁBYTEK products on asko-nabytek.cz. Search the Czech furniture shop ASKO - NÁBYTEK (asko-nabytek.cz) by free text or by product id, one page of 15 products at a time: name, URL, id, price in Czech crowns, the crossed-out price with its label, picture, badges and colours with their links. When a product is cheaper with a promo code, price is what anyone pays without it, coupon gives the offer in the shop's words, and price_with_code and promo_code give its price and its code. coupon also gives an offer of two for the price of one (1+1). Optional: sort (cheapest or most expensive first; best sellers by default), page, limit and a Czech postcode in zipCode, which is checked in the shop's delivery form and named in ships_to; results and prices are the same for every postcode, and one the shop does not know is refused. The cards show no stock, delivery or rating: Get ASKO - NÁBYTEK product gives stock and delivery. When a search opens a product page, items holds that product alone, with its stock line. An empty list means the shop found nothing; a page past the last one is refused.

- Site: asko-nabytek.cz
- Address: `reduck/asko-nabytek.cz/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asko-nabytek.cz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/search-products
```

## Input

- `query` (string, required): The search words, best in Czech (židle, postel 180x200), or a product id such as 4627885.5.
- `page` (integer, optional): The page of results, 15 products a page. has_next_page says when to stop.
- `sort` (string, optional): p-asc: cheapest first (Nejlevnější). p-desc: most expensive first (Nejdražší). Omit for the shop's default, best sellers first (Nejprodávanější).
- `limit` (integer, optional): The most products to return from the page. Omit for all of them.
- `zipCode` (string, optional): A Czech postcode to deliver to, such as 602 00. It is checked in the shop's delivery form; results and prices are the same for every postcode.

## Output

- `url` (string, required): The page the search ended on.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products the shop counts for the search.
- `currency` (string | null, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search ASKO - NÁBYTEK products" do?

Search the Czech furniture shop ASKO - NÁBYTEK (asko-nabytek.cz) by free text or by product id, one page of 15 products at a time: name, URL, id, price in Czech crowns, the crossed-out price with its label, picture, badges and colours with their links. When a product is cheaper with a promo code, price is what anyone pays without it, coupon gives the offer in the shop's words, and price_with_code and promo_code give its price and its code. coupon also gives an offer of two for the price of one (1+1). Optional: sort (cheapest or most expensive first; best sellers by default), page, limit and a Czech postcode in zipCode, which is checked in the shop's delivery form and named in ships_to; results and prices are the same for every postcode, and one the shop does not know is refused. The cards show no stock, delivery or rating: Get ASKO - NÁBYTEK product gives stock and delivery. When a search opens a product page, items holds that product alone, with its stock line. An empty list means the shop found nothing; a page past the last one is refused.

### How do I automatically search ASKO - NÁBYTEK products on asko-nabytek.cz?

Ask an AI agent connected to Reduck to run reduck/asko-nabytek.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/search-products

### Is there a asko-nabytek.cz API to search ASKO - NÁBYTEK products?

You do not need one. "Search ASKO - NÁBYTEK products" drives the real asko-nabytek.cz pages in a browser, so it works whether or not asko-nabytek.cz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to asko-nabytek.cz?

No. It only uses pages of asko-nabytek.cz that are reachable without signing in.

### Does it change anything on asko-nabytek.cz, or only read data?

It only reads. It looks things up on asko-nabytek.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asko-nabytek.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asko-nabytek.cz/search-products
