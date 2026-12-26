# Search Adairs products

Automatically search Adairs products on adairs.com.au. Search Adairs (adairs.com.au, Australian bedding, bath, homewares and furniture) by free text, 29 results a page, with the shop's own sort orders and filters. Each product has its product code, link (which Get Adairs product takes), name, brand, price in Australian dollars and the struck-through price before the discount, the Linen Lovers member price, the offer line (for example "Save up to 25%"), badge, pictures, rating and review count. A product sold in several sizes shows a range: price is its lowest and price_max its highest. availability is "Out of stock for delivery" when the card says so, else null: a card draws no other stock line and no delivery line. filters lists the filters of the result (status, category, size, colour, price band, brand, rating…), whose values go back in the filters input. zipCode, an Australian postcode, sets the delivery suburb as the shop's own box does; ships_to then names it, and is null without it. A search with no match returns an empty list with the shop's message. Adairs corrects misspelt words by itself.

- Site: adairs.com.au
- Address: `reduck/adairs.com.au/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adairs.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/search-products
```

## Input

- `query` (string, required): What to search for, for example "queen sheet set".
- `page` (integer, optional): Page of results, 29 products each.
- `sort` (string, optional): The shop's sort order. Recommended when omitted.
- `limit` (integer, optional): How many products of the page to return, from its top.
- `filters` (array, optional): Filters as group:value, taken from filters of an earlier answer, for example "brand_uFilter:Adairs Kids" or "productStatus_uFilter:Available Online". Values of one group add up.
- `zipCode` (string, optional): Australian postcode to deliver to, for example 3000.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)
- `message` (string | null, optional): What the shop says when nothing matches.

## FAQ

### What does "Search Adairs products" do?

Search Adairs (adairs.com.au, Australian bedding, bath, homewares and furniture) by free text, 29 results a page, with the shop's own sort orders and filters. Each product has its product code, link (which Get Adairs product takes), name, brand, price in Australian dollars and the struck-through price before the discount, the Linen Lovers member price, the offer line (for example "Save up to 25%"), badge, pictures, rating and review count. A product sold in several sizes shows a range: price is its lowest and price_max its highest. availability is "Out of stock for delivery" when the card says so, else null: a card draws no other stock line and no delivery line. filters lists the filters of the result (status, category, size, colour, price band, brand, rating…), whose values go back in the filters input. zipCode, an Australian postcode, sets the delivery suburb as the shop's own box does; ships_to then names it, and is null without it. A search with no match returns an empty list with the shop's message. Adairs corrects misspelt words by itself.

### How do I automatically search Adairs products on adairs.com.au?

Ask an AI agent connected to Reduck to run reduck/adairs.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/search-products

### Is there a adairs.com.au API to search Adairs products?

You do not need one. "Search Adairs products" drives the real adairs.com.au pages in a browser, so it works whether or not adairs.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, message, currency, total_count, has_next_page.

### Do I need to be logged in to adairs.com.au?

No. It only uses pages of adairs.com.au that are reachable without signing in.

### Does it change anything on adairs.com.au, or only read data?

It only reads. It looks things up on adairs.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adairs.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adairs.com.au/search-products
