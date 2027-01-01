# Search ALEX AND ANI products

Automatically search ALEX AND ANI products on alexandani.com. Search the products of ALEX AND ANI (alexandani.com: charm bangles, bracelets, necklaces, earrings, rings) by words, with the shop's sort orders, filters and price range. Returns one page of up to 36 products: id, link and handle (both work in get-product), name, price and the struck-through price before a discount, picture, badges such as Sale or OUTLET, whether it is sold out, and the same piece in other symbols or colours. A sold-out product has no price here: get-product gives it. The shop shows no rating, and its results show no delivery line or offer to unlock: get-product gives the last two. country sets the delivery country and the currency, among those of the shop's picker (US, CA, GB, IE, AU, NZ); the shop takes no postcode. A search with no match, or a page past the last one, returns an empty list with the shop's message.

- Site: alexandani.com
- Address: `reduck/alexandani.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alexandani.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alexandani.com/search-products
```

## Input

- `query` (string, required): Words to search for.
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `sort` (string, optional): Order of the results. The shop's default is relevance.
- `limit` (integer, optional): How many products of the page to return. A page holds 36.
- `country` (string, optional): Country code of the delivery, from the shop's country picker: US (default), CA, GB, IE, AU or NZ. Prices are then in that country's currency. Another country is refused.
- `filters` (array, optional): The shop's filters as name:value, for example filter.p.product_type:Rings. Take them from filters, with include_filters. Values of one filter are alternatives; different filters all apply.
- `price_max` (number, optional): Highest price, in the currency of the country.
- `price_min` (number, optional): Lowest price, in the currency of the country.
- `include_filters` (boolean, optional): Also return the filters that the page offers.

## Output

- `url` (string, required): The page read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): The number of results the shop writes. It stops at 1000. Null when it writes none.
- `filters` (array, optional): With include_filters: the filters of the page and their values, to pass back in filters. Empty otherwise.
- `message` (string | null, optional): The shop's words when nothing matches.

## FAQ

### What does "Search ALEX AND ANI products" do?

Search the products of ALEX AND ANI (alexandani.com: charm bangles, bracelets, necklaces, earrings, rings) by words, with the shop's sort orders, filters and price range. Returns one page of up to 36 products: id, link and handle (both work in get-product), name, price and the struck-through price before a discount, picture, badges such as Sale or OUTLET, whether it is sold out, and the same piece in other symbols or colours. A sold-out product has no price here: get-product gives it. The shop shows no rating, and its results show no delivery line or offer to unlock: get-product gives the last two. country sets the delivery country and the currency, among those of the shop's picker (US, CA, GB, IE, AU, NZ); the shop takes no postcode. A search with no match, or a page past the last one, returns an empty list with the shop's message.

### How do I automatically search ALEX AND ANI products on alexandani.com?

Ask an AI agent connected to Reduck to run reduck/alexandani.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alexandani.com/search-products

### Is there a alexandani.com API to search ALEX AND ANI products?

You do not need one. "Search ALEX AND ANI products" drives the real alexandani.com pages in a browser, so it works whether or not alexandani.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, price_max, price_min, include_filters.

### What does it return?

It returns url, page, items, query, total, filters, message, has_next_page.

### Do I need to be logged in to alexandani.com?

No. It only uses pages of alexandani.com that are reachable without signing in.

### Does it change anything on alexandani.com, or only read data?

It only reads. It looks things up on alexandani.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alexandani.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alexandani.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alexandani.com/search-products
