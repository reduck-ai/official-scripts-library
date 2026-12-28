# Search Cotton On products

Automatically search Cotton On products on cottonon.com. Search Cotton On (cottonon.com) by free text, with the site's sort orders, its filter bar (brand, size, colour as name:value) and a price range. country picks the store of one of the nine countries the site delivers to on this address (US by default, AU, NZ, HK, MY, SG, GB, ZA, BR), with its own products and prices. Returns one page of 60 results: each product's id, URL, name, price, price before discount, coupon, picture, rating and review count, promotion line and colour count, the total count and whether a next page exists. coupon is what the shopper must do to pay less than price: buy several, or type the code the page gives for sale items; it is null when the promotion is already in price. Prices are in currency, that of the country. ships_to is the country the page names. A search with no match returns an empty list.

- Site: cottonon.com
- Address: `reduck/cottonon.com/search-products`
- Updated: 2026-12-27 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cottonon.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cottonon.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: New In filter (newest), Most popular, price_high_to_low, price_low_to_high. Omit for the site's relevance order.
- `country` (string, optional): The country to deliver to, among those of the site's country picker: its store's products and prices are returned.
- `price_max` (number, optional): Maximum price, in the currency of the country's store.
- `price_min` (number, optional): Minimum price, in the currency of the country's store.
- `refinements` (array, optional): Filters of the site's filter bar, each as name:value, e.g. "brand:Cotton On Women", "size:M".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price, as the page gives it.
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)
- `sign_up_offer` (string | null, optional): The offer the page makes to a shopper who subscribes, as written ("Join for 20% Off"). The page does not say which products it covers. Null when it shows none.

## FAQ

### What does "Search Cotton On products" do?

Search Cotton On (cottonon.com) by free text, with the site's sort orders, its filter bar (brand, size, colour as name:value) and a price range. country picks the store of one of the nine countries the site delivers to on this address (US by default, AU, NZ, HK, MY, SG, GB, ZA, BR), with its own products and prices. Returns one page of 60 results: each product's id, URL, name, price, price before discount, coupon, picture, rating and review count, promotion line and colour count, the total count and whether a next page exists. coupon is what the shopper must do to pay less than price: buy several, or type the code the page gives for sale items; it is null when the promotion is already in price. Prices are in currency, that of the country. ships_to is the country the page names. A search with no match returns an empty list.

### How do I automatically search Cotton On products on cottonon.com?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/search-products

### Is there a cottonon.com API to search Cotton On products?

You do not need one. "Search Cotton On products" drives the real cottonon.com pages in a browser, so it works whether or not cottonon.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page, sign_up_offer.

### Do I need to be logged in to cottonon.com?

No. It only uses pages of cottonon.com that are reachable without signing in.

### Does it change anything on cottonon.com, or only read data?

It only reads. It looks things up on cottonon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cottonon.com/search-products
