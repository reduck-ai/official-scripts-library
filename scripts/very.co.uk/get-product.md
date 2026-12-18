# Get very.co.uk product

Automatically get very.co.uk product on very.co.uk. One product of very.co.uk (Very, UK) from its link (…/<id>.prd) or its product number: id, url, name, brand, price in GBP, the was price, saving and saving percent when it is reduced, when the price ends, the badge, images, catalogue number, the options of the shown variant and every variation (colour, size, bundle) with its own price and picture, rating and review count. Stock, delivery and the description are not in the site's product data that a browser can reach and come back null. A product the site no longer sells fails with cause "not_found".

- Site: very.co.uk
- Address: `reduck/very.co.uk/get-product`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/very.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/very.co.uk/get-product
```

## Input

- `id` (string, optional): Or its product number (the id of search-products).
- `url` (string, optional): The product's very.co.uk link (…/<id>.prd), as search-products gives it.

## Output

- `id` (string, required): very.co.uk's product number.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price now, in GBP. Null when none is given.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the site's product data gives no delivery line.
- `condition` (string | null, required): Null: the site's product data states no condition.
- `availability` (string | null, required): Null: the site's product data gives no stock line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the site's product data gives no delivery price.
- `brand` (string | null, optional)
- `options` (object, optional): The options of the shown variant, as the site names them (COLOUR, SIZE).
- `roundel` (string | null, optional): The site's badge on the product, as its id (for example sale).
- `list_price` (number | null, optional): The price before the reduction, when the product is reduced.
- `save_price` (number | null, optional): What the reduction saves, in GBP.
- `variations` (array, optional)
- `save_percent` (number | null, optional)
- `price_ends_at` (string | null, optional): When the current price ends, ISO 8601.
- `catalogue_number` (string | null, optional)

## FAQ

### What does "Get very.co.uk product" do?

One product of very.co.uk (Very, UK) from its link (…/<id>.prd) or its product number: id, url, name, brand, price in GBP, the was price, saving and saving percent when it is reduced, when the price ends, the badge, images, catalogue number, the options of the shown variant and every variation (colour, size, bundle) with its own price and picture, rating and review count. Stock, delivery and the description are not in the site's product data that a browser can reach and come back null. A product the site no longer sells fails with cause "not_found".

### How do I automatically get very.co.uk product on very.co.uk?

Ask an AI agent connected to Reduck to run reduck/very.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/very.co.uk/get-product

### Is there a very.co.uk API to get very.co.uk product?

You do not need one. "Get very.co.uk product" drives the real very.co.uk pages in a browser, so it works whether or not very.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, images, rating, options, roundel, currency, delivery, condition, list_price, save_price, variations, availability, review_count, save_percent, price_ends_at, shipping_price, catalogue_number.

### Do I need to be logged in to very.co.uk?

No. It only uses pages of very.co.uk that are reachable without signing in.

### Does it change anything on very.co.uk, or only read data?

It only reads. It looks things up on very.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/very.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/very.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/very.co.uk/get-product
