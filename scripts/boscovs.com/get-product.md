# Get a Boscov's product

Automatically get a Boscov's product on boscovs.com. Read one boscovs.com product page from its link (as search-products returns it): item number, name, brand, price, the "Ticketed" price it is reduced from, pictures, options (colors, sizes) with each variant's online stock, rating and review count, how it can be had (delivery, store pickup), breadcrumb and description. Prices are in US dollars. A link to a product that is gone fails with an error.

- Site: boscovs.com
- Address: `reduck/boscovs.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boscovs.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boscovs.com/get-product
```

## Input

- `url` (string, required): The product page link, https://www.boscovs.com/product/<name>/<item number>.
- `zipCode` (string, optional): A US ZIP code. Boscov's product page names no delivery place, so this does not change the result.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price in bold, in USD.
- `coupon` (string | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, as the page shows it (one decimal).
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `list_price` (number | null, required): The "Ticketed" price shown beside the price when it is higher. Null when none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `upcs` (array, optional)
- `brand` (string | null, optional)
- `options` (array, optional)
- `variants` (array, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `fulfillment` (array, optional)
- `price_range` (object | null, optional)
- `online_stock` (integer | null, optional)
- `in_stock_online` (boolean | null, optional)
- `rating_distribution` (array, optional)
- `in_store_pickup_only` (boolean | null, optional)

## FAQ

### What does "Get a Boscov's product" do?

Read one boscovs.com product page from its link (as search-products returns it): item number, name, brand, price, the "Ticketed" price it is reduced from, pictures, options (colors, sizes) with each variant's online stock, rating and review count, how it can be had (delivery, store pickup), breadcrumb and description. Prices are in US dollars. A link to a product that is gone fails with an error.

### How do I automatically get a Boscov's product on boscovs.com?

Ask an AI agent connected to Reduck to run reduck/boscovs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boscovs.com/get-product

### Is there a boscovs.com API to get a Boscov's product?

You do not need one. "Get a Boscov's product" drives the real boscovs.com pages in a browser, so it works whether or not boscovs.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, upcs, brand, price, coupon, images, rating, options, currency, delivery, ships_to, variants, condition, list_price, breadcrumbs, description, fulfillment, price_range, availability, online_stock, review_count, shipping_price, in_stock_online, rating_distribution, in_store_pickup_only.

### Do I need to be logged in to boscovs.com?

No. It only uses pages of boscovs.com that are reachable without signing in.

### Does it change anything on boscovs.com, or only read data?

It only reads. It looks things up on boscovs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boscovs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boscovs.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boscovs.com/get-product
