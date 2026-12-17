# Get TCL US store product

Automatically get TCL US store product on tcl.com. Read one product of the TCL US online store (us.tcl.com) from its URL or its handle, optionally for one size or option by its variant id. Returns the product id, name, SKU, series, price and regular price with the store's labels and discount badge, availability of the shown variant, rating and review count, every picture, the feature list, the breadcrumb, the size picker (each value with its variant id and whether it is sold), every variant with its own price, regular price and stock, and the specification table of the shown variant, by section. The written reviews load in a widget of their own and are not part of this output. An unknown product is refused.

- Site: tcl.com
- Address: `reduck/tcl.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tcl.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tcl.com/get-product
```

## Input

- `url` (string, optional): The product's page on us.tcl.com, e.g. https://us.tcl.com/products/qm8k-series-qd-mini-led-qled-4k-uhd-smart-tv-with-google-tv, as list_deals and search-products return it. Give url or handle.
- `handle` (string, optional): The last part of the product URL, e.g. qm8k-series-qd-mini-led-qled-4k-uhd-smart-tv-with-google-tv.
- `variant_id` (string, optional): A size or option of the product, by its id from variants. Default: the variant the store shows first.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `handle` (string, required)
- `images` (array, required)
- `options` (array, required)
- `currency` (string | null, required)
- `variants` (array, required)
- `specifications` (array, required): The specification table of the shown variant, by section.
- `sku` (string | null, optional)
- `brand` (string | null, optional): As the store's product data writes it.
- `rating` (number | null, optional): Average stars out of 5; null when the product has no review.
- `series` (string | null, optional)
- `available` (boolean | null, optional): False when the store shows the shown variant as sold out.
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck price before the discount; null when not reduced.
- `price_text` (string | null, optional)
- `variant_id` (string | null, optional)
- `description` (string | null, optional): The store's product description (a list of features, one per line).
- `availability` (string | null, optional): The schema.org availability the store states for the shown variant, e.g. InStock or OutOfStock.
- `review_count` (integer | null, optional)
- `savings_label` (string | null, optional): e.g. Save $1,200.00.
- `variant_title` (string | null, optional)
- `discount_label` (string | null, optional): e.g. 48% OFF.
- `question_count` (integer | null, optional)
- `feature_bullets` (array, optional)
- `list_price_text` (string | null, optional)
- `rating_breakdown` (object | null, optional): Number of reviews per star, e.g. {"5_star": 25}. Null when the browser answered the review summary from its cache.
- `recommended_count` (integer | null, optional)
- `reviews_product_id` (string | null, optional): The id the store's reviews are filed under (the shown SKU).
- `not_recommended_count` (integer | null, optional)

## FAQ

### What does "Get TCL US store product" do?

Read one product of the TCL US online store (us.tcl.com) from its URL or its handle, optionally for one size or option by its variant id. Returns the product id, name, SKU, series, price and regular price with the store's labels and discount badge, availability of the shown variant, rating and review count, every picture, the feature list, the breadcrumb, the size picker (each value with its variant id and whether it is sold), every variant with its own price, regular price and stock, and the specification table of the shown variant, by section. The written reviews load in a widget of their own and are not part of this output. An unknown product is refused.

### How do I automatically get TCL US store product on tcl.com?

Ask an AI agent connected to Reduck to run reduck/tcl.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/get-product

### Is there a tcl.com API to get TCL US store product?

You do not need one. "Get TCL US store product" drives the real tcl.com pages in a browser, so it works whether or not tcl.com offers an API for this.

### What information do I need to provide?

Optional: url, handle, variant_id.

### What does it return?

It returns id, sku, url, name, brand, price, handle, images, rating, series, options, currency, variants, available, image_url, breadcrumb, list_price, price_text, variant_id, description, availability, review_count, savings_label, variant_title, discount_label, question_count, specifications, feature_bullets, list_price_text, rating_breakdown, recommended_count, reviews_product_id, not_recommended_count.

### Do I need to be logged in to tcl.com?

No. It only uses pages of tcl.com that are reachable without signing in.

### Does it change anything on tcl.com, or only read data?

It only reads. It looks things up on tcl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tcl.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tcl.com/get-product
