# Search Decathlon Brazil products

Automatically search Decathlon Brazil products on decathlon.com.br. Search Decathlon Brazil (decathlon.com.br, Portuguese site, prices in Brazilian reais; sports retailer and marketplace) by free text, with the site's sort orders, its filters (product type, gender, brand, size, sport, seller and more) and a price range. Returns one page of up to 24 products in the site's order, the total count, whether a next page exists, and the filters this search offers with the values to pass back in filters. Each product has its id and link (Get Decathlon Brazil product takes either), name, brand, price as the card shows it first (price_note says "a vista" when it is the price paid at once by Pix), the price by card, the struck-through price, discount, coupon (what to do to pay less than the price: a code to type, several units to buy), cashback, badges such as "Baixou o preço", picture, seller (Decathlon or a marketplace seller), rating, review count, the free delivery line of the card and its sizes with their own prices. With zipCode, a Brazilian postcode (CEP), the results are those sold there and ships_to names it; cards give no delivery price or date, which Get Decathlon Brazil product gives for a postcode. A product out of stock has a null price and "Produto indisponível" as availability. The site goes up to 50 pages. A search with no match, or a page after the last one, returns an empty list.

- Site: decathlon.com.br
- Address: `reduck/decathlon.com.br/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, in Portuguese, for example "mochila de trilha".
- `page` (integer, optional): Result page, 24 products a page, 50 pages at most.
- `sort` (string, optional): Sort order: relevance (the default), price_asc, price_desc, best_selling, newest, discount (biggest first).
- `limit` (integer, optional): Keep only the first products of the page.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "brand:quechua". Two values of one key widen the search, two keys narrow it.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100, to get what is sold there.
- `max_price` (number, optional): Highest price, in reais, on the price by card (before the Pix discount).
- `min_price` (number, optional): Lowest price, in reais, on the price by card (before the Pix discount).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Decathlon Brazil products" do?

Search Decathlon Brazil (decathlon.com.br, Portuguese site, prices in Brazilian reais; sports retailer and marketplace) by free text, with the site's sort orders, its filters (product type, gender, brand, size, sport, seller and more) and a price range. Returns one page of up to 24 products in the site's order, the total count, whether a next page exists, and the filters this search offers with the values to pass back in filters. Each product has its id and link (Get Decathlon Brazil product takes either), name, brand, price as the card shows it first (price_note says "a vista" when it is the price paid at once by Pix), the price by card, the struck-through price, discount, coupon (what to do to pay less than the price: a code to type, several units to buy), cashback, badges such as "Baixou o preço", picture, seller (Decathlon or a marketplace seller), rating, review count, the free delivery line of the card and its sizes with their own prices. With zipCode, a Brazilian postcode (CEP), the results are those sold there and ships_to names it; cards give no delivery price or date, which Get Decathlon Brazil product gives for a postcode. A product out of stock has a null price and "Produto indisponível" as availability. The site goes up to 50 pages. A search with no match, or a page after the last one, returns an empty list.

### How do I automatically search Decathlon Brazil products on decathlon.com.br?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/search-products

### Is there a decathlon.com.br API to search Decathlon Brazil products?

You do not need one. "Search Decathlon Brazil products" drives the real decathlon.com.br pages in a browser, so it works whether or not decathlon.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, max_price, min_price.

### What does it return?

It returns url, page, items, query, filters, currency, total_count, has_next_page.

### Do I need to be logged in to decathlon.com.br?

No. It only uses pages of decathlon.com.br that are reachable without signing in.

### Does it change anything on decathlon.com.br, or only read data?

It only reads. It looks things up on decathlon.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.br/search-products
