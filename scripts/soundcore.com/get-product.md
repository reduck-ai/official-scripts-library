# Get soundcore US product

Automatically get soundcore US product on soundcore.com. Read one product of the soundcore US store (soundcore.com) from its URL or its handle, optionally one variant of it. Returns the product as its page shows it: name, subtitle, brand, the price of the variant read and its price before the discount, the deal badge (for example "$20 OFF") and the date the price is valid until, stock, rating and review count, breadcrumb, pictures, description, the spec rows, the options (for example Color) with the state of each value, every variant with its own price, stock and URL, and the first page of reviews (5 a page) with the number of review pages. Without a variant, the variant read is the one the page selects: the first one in stock. A handle the store does not have fails with a clear error. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

- Site: soundcore.com
- Address: `reduck/soundcore.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/soundcore.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/soundcore.com/get-product
```

## Input

- `product` (string, required): The product's URL on soundcore.com (as search-products and list_deals return it, a ?variant= in it selects that variant), or its handle, the last part of that URL (for example p40i-a3955011).
- `variant_id` (string, optional): The variant to read, as variants[].id returns it. Omit to read the variant the page selects.

## Output

- `url` (string, required): The page of the variant read.
- `name` (string, required)
- `handle` (string, required)
- `variants` (array, required): Every variant of the product.
- `requested` (string, required): The product arg as the caller passed it.
- `product_id` (string, required)
- `variant_id` (string, required): The variant read.
- `sku` (string | null, optional)
- `deal` (string | null, optional): The badge on the product's pictures, as the page shows it, for example "$20 OFF". Null when there is none.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price of the variant read now, deal included.
- `images` (array, optional): Every picture of the product's gallery, in order.
- `rating` (number | null, optional): Average stars out of 5.
- `options` (array, optional): Each option of the product (for example Color), with its values in the page's order. Empty when the product has one variant only.
- `reviews` (array, optional): The reviews the product page shows (its first page of reviews, 5 at most).
- `currency` (string | null, optional): ISO 4217 code of the prices: USD.
- `subtitle` (string | null, optional): The line under the name.
- `available` (boolean, optional): Whether the variant read can be bought.
- `image_url` (string | null, optional): The picture of the variant read.
- `attributes` (object, optional): The spec rows of the page, name to value, for example {"Playtime": "12H/60H"}. Empty when the page has none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through regular price, when the variant sells below it; else null.
- `description` (string | null, optional)
- `availability` (string | null, optional): The store's stock state of the variant read, for example InStock or OutOfStock.
- `product_type` (string | null, optional): The store's type of the product, for example headphone.
- `review_count` (integer | null, optional)
- `review_pages` (integer | null, optional): The number of pages of reviews the page's review list has, 5 reviews a page.
- `price_valid_until` (string | null, optional): The date the store gives as the end of the price, YYYY-MM-DD.

## FAQ

### What does "Get soundcore US product" do?

Read one product of the soundcore US store (soundcore.com) from its URL or its handle, optionally one variant of it. Returns the product as its page shows it: name, subtitle, brand, the price of the variant read and its price before the discount, the deal badge (for example "$20 OFF") and the date the price is valid until, stock, rating and review count, breadcrumb, pictures, description, the spec rows, the options (for example Color) with the state of each value, every variant with its own price, stock and URL, and the first page of reviews (5 a page) with the number of review pages. Without a variant, the variant read is the one the page selects: the first one in stock. A handle the store does not have fails with a clear error. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

### How do I automatically get soundcore US product on soundcore.com?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/get-product

### Is there a soundcore.com API to get soundcore US product?

You do not need one. "Get soundcore US product" drives the real soundcore.com pages in a browser, so it works whether or not soundcore.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: variant_id.

### What does it return?

It returns sku, url, deal, name, brand, price, handle, images, rating, options, reviews, currency, subtitle, variants, available, image_url, requested, attributes, breadcrumb, list_price, product_id, variant_id, description, availability, product_type, review_count, review_pages, price_valid_until.

### Do I need to be logged in to soundcore.com?

No. It only uses pages of soundcore.com that are reachable without signing in.

### Does it change anything on soundcore.com, or only read data?

It only reads. It looks things up on soundcore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/soundcore.com/get-product
