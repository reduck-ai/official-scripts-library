# Search LEGO.com products

Automatically search LEGO.com products on lego.com. Search the official LEGO.com shop by free text, in the US store or, with a country, in the store LEGO.com's location picker gives for that delivery destination (in English when that store offers it), with its sort orders and the filters of its Filters panel (availability, theme, product type, interest, age, featured flags), one page of 24 results at a time. Returns query, page, total, currency, has_next_page, the filters the page offers for this search with their counts (pass a term option's group key and value back in filters), the sort options, and items: product code, name, theme, url, price and the struck-through price with the sale percentage when on sale, price range of a product with several variants, images, availability text ("Available now", "Will ship by December 26, 2026", "Retired product"), rating out of 5 as the card shows it, badges (Exclusives, New, Retiring soon), age range, piece count, Insiders points, and the delivery destination the page names in ships_to ("United States"). A card shows no review count and no delivery line, so review_count, shipping_price and delivery are null: Get LEGO.com product gives them. Some queries send the shopper to another page, given in redirect_url: a set number to its product, which is then the one item; a theme or a category, with no items. A country the picker does not offer fails with cause "unknown_country".

- Site: lego.com
- Address: `reduck/lego.com/search-products`
- Updated: 2026-12-20 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lego.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lego.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "star wars" or a set number.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: RELEVANCE_DESC (Relevance), AVAILABILITY_DATE_DESC (Newest), PRICE_ASC, PRICE_DESC, PIECE_COUNT_DESC (Piece count high to low), RATING_DESC (Rating), NAME_ASC (A-Z).
- `country` (string, optional): A country code (NL) of LEGO.com's location picker: the search of the store that delivers there, in its currency, in English when that store offers it. Without it, the United States store.
- `filters` (array, optional): Filters of the Filters panel, each as the group key and value of an option from filters of an earlier result for the same query, e.g. {"key":"variants.attributes.flags.key","value":"new"}. Options of one group are alternatives; groups all apply. Only options with a value can be passed (not the price and piece-count ranges).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `filters` (array, required)
- `currency` (string | null, required)
- `sort_options` (array, required)
- `has_next_page` (boolean, required)
- `redirect_url` (string | null, optional): The page LEGO.com sends this query to instead of a list of results, when it does.

## FAQ

### What does "Search LEGO.com products" do?

Search the official LEGO.com shop by free text, in the US store or, with a country, in the store LEGO.com's location picker gives for that delivery destination (in English when that store offers it), with its sort orders and the filters of its Filters panel (availability, theme, product type, interest, age, featured flags), one page of 24 results at a time. Returns query, page, total, currency, has_next_page, the filters the page offers for this search with their counts (pass a term option's group key and value back in filters), the sort options, and items: product code, name, theme, url, price and the struck-through price with the sale percentage when on sale, price range of a product with several variants, images, availability text ("Available now", "Will ship by December 26, 2026", "Retired product"), rating out of 5 as the card shows it, badges (Exclusives, New, Retiring soon), age range, piece count, Insiders points, and the delivery destination the page names in ships_to ("United States"). A card shows no review count and no delivery line, so review_count, shipping_price and delivery are null: Get LEGO.com product gives them. Some queries send the shopper to another page, given in redirect_url: a set number to its product, which is then the one item; a theme or a category, with no items. A country the picker does not offer fails with cause "unknown_country".

### How do I automatically search LEGO.com products on lego.com?

Ask an AI agent connected to Reduck to run reduck/lego.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/search-products

### Is there a lego.com API to search LEGO.com products?

You do not need one. "Search LEGO.com products" drives the real lego.com pages in a browser, so it works whether or not lego.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, filters.

### What does it return?

It returns url, page, items, query, total, filters, currency, redirect_url, sort_options, has_next_page.

### Do I need to be logged in to lego.com?

No. It only uses pages of lego.com that are reachable without signing in.

### Does it change anything on lego.com, or only read data?

It only reads. It looks things up on lego.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lego.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lego.com/search-products
