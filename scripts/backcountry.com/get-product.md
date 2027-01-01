# Get Backcountry product

Automatically get Backcountry product on backcountry.com. Read one product page of Backcountry.com (US) from its URL: id, name, brand, price range in US dollars, regular price and "up to % off" when some variants are on sale, promotion label, pictures, colours, sizes, each variant (SKU) with its colour, size, price, regular price and stock, rating and review count, highlights, specifications, description and category path. A URL that no longer leads to a product fails with cause "not_found".

- Site: backcountry.com
- Address: `reduck/backcountry.com/get-product`
- Updated: 2026-12-31 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backcountry.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backcountry.com/get-product
```

## Input

- `url` (string, required): The product's page, as Search Backcountry products returns it (https://www.backcountry.com/patagonia-down-sweater-jacket-mens), or its path (/patagonia-down-sweater-jacket-mens).

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required): The lowest price the page shows, in US dollars (the first of a range such as $191.20 - $239.00).
- `coupon` (string | null, required): The member offer the page shows under Add To Cart, in its words, with its terms ("$41.50 Cash Back on this item, with Summit Club+ ($49/year membership — US billing address required)"). Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, to one decimal as the page shows it. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null in this version.
- `ships_to` (string | null, required): Null: Backcountry names no delivery place; it delivers in the US only.
- `condition` (string | null, required): Null: Backcountry states no condition.
- `availability` (string | null, required): Null: the page draws no stock line; out-of-stock sizes are crossed out (see variants and in_stock).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows free shipping only above an order minimum.
- `brand` (string | null, optional)
- `promo` (string | null, optional): The promotion label the page shows, for example "Holiday Sale".
- `sizes` (array, optional)
- `specs` (array, optional)
- `colors` (array, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional)
- `price_max` (number | null, optional)
- `categories` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The regular price of the product in the site's data, when some variants are on sale. Null otherwise.
- `description` (string | null, optional)
- `max_discount_percent` (number | null, optional)

## FAQ

### What does "Get Backcountry product" do?

Read one product page of Backcountry.com (US) from its URL: id, name, brand, price range in US dollars, regular price and "up to % off" when some variants are on sale, promotion label, pictures, colours, sizes, each variant (SKU) with its colour, size, price, regular price and stock, rating and review count, highlights, specifications, description and category path. A URL that no longer leads to a product fails with cause "not_found".

### How do I automatically get Backcountry product on backcountry.com?

Ask an AI agent connected to Reduck to run reduck/backcountry.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backcountry.com/get-product

### Is there a backcountry.com API to get Backcountry product?

You do not need one. "Get Backcountry product" drives the real backcountry.com pages in a browser, so it works whether or not backcountry.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, promo, sizes, specs, colors, coupon, images, rating, currency, delivery, in_stock, ships_to, variants, condition, price_max, categories, highlights, list_price, description, availability, review_count, shipping_price, max_discount_percent.

### Do I need to be logged in to backcountry.com?

No. It only uses pages of backcountry.com that are reachable without signing in.

### Does it change anything on backcountry.com, or only read data?

It only reads. It looks things up on backcountry.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backcountry.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backcountry.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backcountry.com/get-product
