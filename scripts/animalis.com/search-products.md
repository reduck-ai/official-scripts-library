# Search Animalis products

Automatically search Animalis products on animalis.com. Search the Animalis pet store (animalis.com, France) for products: 24 per page, each with its name, brand, URL and id for Get Animalis product, picture, price (the lowest of its sizes, with the highest beside it), price before a discount, coupon, promotion badges, unit price, size options, rating and review count. coupon is what the shopper must do to pay less than price, in the store's words: a multi-buy offer ("6+1 offert") and the code of the store's banner, for example for a first order; it is never taken off price, and Get Animalis product gives the offer's condition. Takes the site's sorts and its filters (category, brand, age, species, promotions, price range and the others it lists in refinements). Returns the total count, the filters available for this search, and next_page. An empty items list means the store found nothing.

- Site: animalis.com
- Address: `reduck/animalis.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/animalis.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/animalis.com/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the search box.
- `page` (integer, optional): The page of results, 24 products each.
- `sort` (string, optional): The order of the results: the site's default, its best sellers, price ascending or descending, best rated.
- `limit` (integer, optional): The most products to return from the page.
- `max_price` (number, optional): Highest price, in euros.
- `min_price` (number, optional): Lowest price, in euros.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call (for example brand:Royal Canin, category:120187, isSale:Articles en offre). Values of one group are combined as the site does.

## Output

- `items` (array, required)
- `total` (integer | null, required)
- `next_page` (integer | null, required)
- `url` (string, optional)
- `sorts` (array, optional)
- `currency` (string, optional)
- `refinements` (array, optional)

## FAQ

### What does "Search Animalis products" do?

Search the Animalis pet store (animalis.com, France) for products: 24 per page, each with its name, brand, URL and id for Get Animalis product, picture, price (the lowest of its sizes, with the highest beside it), price before a discount, coupon, promotion badges, unit price, size options, rating and review count. coupon is what the shopper must do to pay less than price, in the store's words: a multi-buy offer ("6+1 offert") and the code of the store's banner, for example for a first order; it is never taken off price, and Get Animalis product gives the offer's condition. Takes the site's sorts and its filters (category, brand, age, species, promotions, price range and the others it lists in refinements). Returns the total count, the filters available for this search, and next_page. An empty items list means the store found nothing.

### How do I automatically search Animalis products on animalis.com?

Ask an AI agent connected to Reduck to run reduck/animalis.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/animalis.com/search-products

### Is there a animalis.com API to search Animalis products?

You do not need one. "Search Animalis products" drives the real animalis.com pages in a browser, so it works whether or not animalis.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, max_price, min_price, refinements.

### What does it return?

It returns url, items, sorts, total, currency, next_page, refinements.

### Do I need to be logged in to animalis.com?

No. It only uses pages of animalis.com that are reachable without signing in.

### Does it change anything on animalis.com, or only read data?

It only reads. It looks things up on animalis.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/animalis.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/animalis.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/animalis.com/search-products
