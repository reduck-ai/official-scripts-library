# Get Sonos US product

Automatically get Sonos US product on sonos.com. Read one product of Sonos's US store (sonos.com/en-us) from its URL or its id (the slug after /en-us/shop/, as search-products and list_deals return it). Returns its name, descriptions, breadcrumb, badges, price and price before a discount in USD (with the text the page writes), saving message, rating, review count, rating breakdown and recommend rate, the reviews the page carries, availability and add-to-cart label, its color variants (each with id, URL, SKU, GTIN, price and availability), the sets it belongs to, the tech specs, the gallery pictures, shipping and return terms. Products sold only through installers show price null. An id or URL that Sonos does not know fails with a UserError.

- Site: sonos.com
- Address: `reduck/sonos.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sonos.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sonos.com/get-product
```

## Input

- `product` (string, required): The product's URL (https://www.sonos.com/en-us/shop/era-100-black) or its id (era-100-black), as search-products and list_deals return them.

## Output

- `id` (string, required): Slug of the page read (/en-us/shop/<id>): the selected color variant.
- `url` (string, required): Page read.
- `name` (string | null, required)
- `price` (number | null, required): Price of the selected variant in USD (the sale price when reduced). Null when the page shows none.
- `images` (array, required): Pictures of the gallery, in order.
- `currency` (string | null, required): USD when a price is shown.
- `variants` (array, required): Every color of the product, in page order.
- `requested` (string, required): The product the caller passed.
- `list_price` (number | null, required): Crossed-out price in USD, null when not reduced.
- `sku` (string | null, optional): SKU of the selected variant.
- `gtin` (string | null, optional): GTIN-13 of the selected variant.
- `sets` (array, optional): The product and the sets it belongs to, from the page's Selected picker.
- `brand` (string | null, optional)
- `color` (string | null, optional): Color of the selected variant.
- `specs` (array, optional): Rows of the Tech Specs block, each with its tab.
- `badges` (array, optional): Badges of the page as written (e.g. Save 18%, Installation required).
- `rating` (number | null, optional): Average stars out of 5, null when the product has no rating.
- `reviews` (array, optional): The reviews the page carries (the latest few). get-product-reviews returns them all.
- `group_id` (string | null, optional): Sonos's id for the product across its colors.
- `image_url` (string | null, optional): Main picture.
- `breadcrumb` (array, optional): Category path, e.g. Shop, Speakers. Empty when the page shows none (sets).
- `cart_label` (string | null, optional): Label of the add-to-cart button (e.g. Add to cart, Notify me).
- `price_text` (string | null, optional)
- `description` (string | null, optional): Full product description.
- `return_days` (integer | null, optional): Return window in days that Sonos declares, null when none.
- `availability` (string | null, optional): Stock of the selected variant as Sonos declares it (InStock, OutOfStock, PreOrder...).
- `cart_enabled` (boolean | null, optional)
- `free_returns` (boolean | null, optional): True when Sonos declares returns free, null when it declares no return fees.
- `review_count` (integer | null, optional)
- `shipping_cost` (number | null, optional): Shipping rate in USD that Sonos declares for the US (0 for free shipping), null when none is declared.
- `list_price_text` (string | null, optional)
- `discount_message` (string | null, optional): Saving message (e.g. Save $40).
- `rating_breakdown` (object | null, optional): Number of reviews per star, e.g. {"5_star": 6266}. Null when the page shows no breakdown.
- `recommend_percent` (integer | null, optional): Percent of reviewers who would recommend it, null when not shown.
- `short_description` (string | null, optional): Line under the price.

## FAQ

### What does "Get Sonos US product" do?

Read one product of Sonos's US store (sonos.com/en-us) from its URL or its id (the slug after /en-us/shop/, as search-products and list_deals return it). Returns its name, descriptions, breadcrumb, badges, price and price before a discount in USD (with the text the page writes), saving message, rating, review count, rating breakdown and recommend rate, the reviews the page carries, availability and add-to-cart label, its color variants (each with id, URL, SKU, GTIN, price and availability), the sets it belongs to, the tech specs, the gallery pictures, shipping and return terms. Products sold only through installers show price null. An id or URL that Sonos does not know fails with a UserError.

### How do I automatically get Sonos US product on sonos.com?

Ask an AI agent connected to Reduck to run reduck/sonos.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/get-product

### Is there a sonos.com API to get Sonos US product?

You do not need one. "Get Sonos US product" drives the real sonos.com pages in a browser, so it works whether or not sonos.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, sku, url, gtin, name, sets, brand, color, price, specs, badges, images, rating, reviews, currency, group_id, variants, image_url, requested, breadcrumb, cart_label, list_price, price_text, description, return_days, availability, cart_enabled, free_returns, review_count, shipping_cost, list_price_text, discount_message, rating_breakdown, recommend_percent, short_description.

### Do I need to be logged in to sonos.com?

No. It only uses pages of sonos.com that are reachable without signing in.

### Does it change anything on sonos.com, or only read data?

It only reads. It looks things up on sonos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sonos.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sonos.com/get-product
