# Search Besson products

Automatically search Besson products on besson-shoes.com. Search the shoes, clothes and bags of Besson (besson-shoes.com) by free text, with the shop's own sort and filters (brand, discount rate, category, gender, size, colour, material and others). Returns one page of results, up to 39: each product's reference, name, brand, price, price before a discount, picture, rating, review count, colours and sizes with their stock. member_price is the lower price kept for members of the loyalty programme, and member_offer the condition the page gives for it; price is what everyone else pays. filters lists the filters of this search, to pass back as group:value. country chooses the store of a country Besson delivers to. An empty items with a message means the shop found nothing. The results show no delivery or stock line: Get Besson product gives them.

- Site: besson-shoes.com
- Address: `reduck/besson-shoes.com/search-products`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/besson-shoes.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/search-products
```

## Input

- `query` (string, required): Free-text search query, or the reference of a product. In French for France, Monaco and Belgium, in Spanish for Spain, in English for the other countries.
- `page` (integer, optional): Result page, 39 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Default: relevance.
- `limit` (integer, optional): The most products to return from the page.
- `country` (string, optional): The country to deliver to, as a code: FR (default), MC, BE, ES, DE, IT, LU, NL or PT.
- `filters` (array, optional): Filters as group:value, taken from filters of an earlier call for the same query, for example brand:375. Values of one group are alternatives; different groups all apply.
- `direction` (string, optional): Direction of the sort: asc for the cheapest first with price.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `has_next_page` (boolean, required)
- `message` (string | null, optional): What the page says when it has no product to show.
- `member_offer` (string | null, optional): The condition of the member prices, as the page writes it. Null when the page shows none.
- `announcements` (array, optional): The messages of the bar at the top of the page, for the whole shop. One can give a discount code and what it applies to.

## FAQ

### What does "Search Besson products" do?

Search the shoes, clothes and bags of Besson (besson-shoes.com) by free text, with the shop's own sort and filters (brand, discount rate, category, gender, size, colour, material and others). Returns one page of results, up to 39: each product's reference, name, brand, price, price before a discount, picture, rating, review count, colours and sizes with their stock. member_price is the lower price kept for members of the loyalty programme, and member_offer the condition the page gives for it; price is what everyone else pays. filters lists the filters of this search, to pass back as group:value. country chooses the store of a country Besson delivers to. An empty items with a message means the shop found nothing. The results show no delivery or stock line: Get Besson product gives them.

### How do I automatically search Besson products on besson-shoes.com?

Ask an AI agent connected to Reduck to run reduck/besson-shoes.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/search-products

### Is there a besson-shoes.com API to search Besson products?

You do not need one. "Search Besson products" drives the real besson-shoes.com pages in a browser, so it works whether or not besson-shoes.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, direction.

### What does it return?

It returns url, page, items, query, filters, message, member_offer, announcements, has_next_page.

### Do I need to be logged in to besson-shoes.com?

No. It only uses pages of besson-shoes.com that are reachable without signing in.

### Does it change anything on besson-shoes.com, or only read data?

It only reads. It looks things up on besson-shoes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/besson-shoes.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/besson-shoes.com/search-products
