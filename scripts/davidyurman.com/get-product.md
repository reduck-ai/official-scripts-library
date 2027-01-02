# Get David Yurman product

Automatically get David Yurman product on davidyurman.com. Read one product of David Yurman (davidyurman.com) from its URL or its product id, for a shipping country the site offers (US by default, or CA, FR, GB, IT, DE): the id of the page it ends on, name, price and the top of a price range, price before a discount when shown, currency, pictures, stock or pre-order line, delivery line and its cost, the country it ships to, style number, details, and the colours and sizes shown with the selected and unavailable ones. High jewelry sold by appointment has a null price, as its page shows none. The store shows no ratings, reviews or coupons: those fields are null. A product that is gone, or not sold in that country, fails with cause "not_found".

- Site: davidyurman.com
- Address: `reduck/davidyurman.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/davidyurman.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/get-product
```

## Input

- `id` (string, optional): The product id (for example 883932261622), as search-products returns it. Used when url is not given.
- `url` (string, optional): The product page on davidyurman.com, as search-products returns it.
- `country` (string, optional): Country code of the delivery, which sets the store, its prices and its currency: US, CA, FR, GB, IT or DE, the countries of the site's picker. By default the country of the url, else US.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `upc` (string | null, optional)
- `badge` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional)
- `rating` (number | null, optional)
- `details` (array, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `price_max` (number | null, optional)
- `collection` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `style_number` (string | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get David Yurman product" do?

Read one product of David Yurman (davidyurman.com) from its URL or its product id, for a shipping country the site offers (US by default, or CA, FR, GB, IT, DE): the id of the page it ends on, name, price and the top of a price range, price before a discount when shown, currency, pictures, stock or pre-order line, delivery line and its cost, the country it ships to, style number, details, and the colours and sizes shown with the selected and unavailable ones. High jewelry sold by appointment has a null price, as its page shows none. The store shows no ratings, reviews or coupons: those fields are null. A product that is gone, or not sold in that country, fails with cause "not_found".

### How do I automatically get David Yurman product on davidyurman.com?

Ask an AI agent connected to Reduck to run reduck/davidyurman.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/get-product

### Is there a davidyurman.com API to get David Yurman product?

You do not need one. "Get David Yurman product" drives the real davidyurman.com pages in a browser, so it works whether or not davidyurman.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, upc, url, name, badge, price, sizes, colors, coupon, images, rating, details, currency, delivery, in_stock, ships_to, condition, price_max, collection, list_price, price_text, availability, review_count, style_number, shipping_price.

### Do I need to be logged in to davidyurman.com?

No. It only uses pages of davidyurman.com that are reachable without signing in.

### Does it change anything on davidyurman.com, or only read data?

It only reads. It looks things up on davidyurman.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/davidyurman.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/davidyurman.com/get-product
