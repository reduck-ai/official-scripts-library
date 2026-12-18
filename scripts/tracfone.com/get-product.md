# Get Tracfone product

Automatically get Tracfone product on tracfone.com. Read one product page of Tracfone.com from its URL (as tracfone.com/search-products and tracfone.com/list_deals return it) or its page slug (for example samsung-galaxy-a16-5g-prepaid). Returns the title, part number, brand, description, the promotion line, the price and the price before the discount of the colour the page shows, its stock status, every colour variant with its own price, price before discount and image, the spec rows (display, camera, battery…), the pictures and the breadcrumb. The rating, review count, rating breakdown and latest reviews come from the page's reviews panel; reviews_loaded is false when the panel gave nothing in this run, and the rating breakdown and written-review count are empty when only the panel's summary loaded. A URL that is not a product page is refused.

- Site: tracfone.com
- Address: `reduck/tracfone.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tracfone.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tracfone.com/get-product
```

## Input

- `url` (string, required): The URL of the product page (https://www.tracfone.com/phone/<slug>), or the slug of a phone page.

## Output

- `url` (string, required)
- `specs` (object, required): The spec rows of the page, name to value.
- `title` (string | null, required)
- `images` (array, required)
- `reviews` (array, required): The latest written reviews the page shows (its first page of reviews).
- `variants` (array, required): Each colour of the product with its own price.
- `product_id` (string, required): Tracfone's part number of the product.
- `reviews_loaded` (boolean, required): False when the page's reviews panel sent no reviews in this run: rating, review_count, rating_breakdown and reviews are then empty, not zero.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional): Price of the colour the page shows, in currency.
- `rating` (number | null, optional): Average stars out of 5.
- `currency` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `image_url` (string | null, optional)
- `promotion` (string | null, optional): The promotion line under the title, as written, for example a free phone with a plan.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The retail price the page strikes through, null when there is no discount.
- `description` (string | null, optional)
- `review_count` (integer | null, optional): All ratings, with or without text.
- `stock_status` (string | null, optional): The site's stock status of the colour shown, for example Available.
- `rating_breakdown` (array, optional): Number of ratings per star value.
- `reviews_with_text` (integer | null, optional): The number of reviews with text the reviews panel holds.

## FAQ

### What does "Get Tracfone product" do?

Read one product page of Tracfone.com from its URL (as tracfone.com/search-products and tracfone.com/list_deals return it) or its page slug (for example samsung-galaxy-a16-5g-prepaid). Returns the title, part number, brand, description, the promotion line, the price and the price before the discount of the colour the page shows, its stock status, every colour variant with its own price, price before discount and image, the spec rows (display, camera, battery…), the pictures and the breadcrumb. The rating, review count, rating breakdown and latest reviews come from the page's reviews panel; reviews_loaded is false when the panel gave nothing in this run, and the rating breakdown and written-review count are empty when only the panel's summary loaded. A URL that is not a product page is refused.

### How do I automatically get Tracfone product on tracfone.com?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/get-product

### Is there a tracfone.com API to get Tracfone product?

You do not need one. "Get Tracfone product" drives the real tracfone.com pages in a browser, so it works whether or not tracfone.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, brand, color, price, specs, title, images, rating, reviews, currency, in_stock, variants, image_url, promotion, breadcrumb, list_price, product_id, description, review_count, stock_status, reviews_loaded, rating_breakdown, reviews_with_text.

### Do I need to be logged in to tracfone.com?

No. It only uses pages of tracfone.com that are reachable without signing in.

### Does it change anything on tracfone.com, or only read data?

It only reads. It looks things up on tracfone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tracfone.com/get-product
