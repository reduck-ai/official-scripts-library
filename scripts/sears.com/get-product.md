# Get Sears product

Automatically get Sears product on sears.com. Get one Sears product from its URL or its product id (as search-products returns them). Returns its title, brand, model number, UPC, price in USD with the price as shown, the regular price and savings when discounted, sale, clearance and deal flags, stock, available quantity, delivery estimate and shipping options for the page's default ZIP, the seller and the number of offers, breadcrumb, all pictures, short and full description, specifications by group, the options of a product with variants (size, colour) with their values, and its reviews: average rating, review count, share of reviewers who recommend it, the ratings per star and the first page of reviews (up to 10). A product id that Sears does not know fails with an error that says so.

- Site: sears.com
- Address: `reduck/sears.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sears.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sears.com/get-product
```

## Input

- `product` (string, required): The product's URL on sears.com, or its id (for example A114554744), as search-products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `title` (string, required)
- `images` (array, required)
- `reviews` (array, required): The first page of reviews (up to 10, newest first) that the page shows; get-product-reviews gives them all.
- `requested` (string, required): The product arg as the caller passed it.
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): In USD.
- `rating` (number | null, optional): Average stars out of 5; null with no review.
- `seller` (object | null, optional)
- `on_sale` (boolean | null, optional)
- `options` (array, optional): The choices of a product with variants (size, colour...), with the values the page offers.
- `savings` (number | null, optional): In USD.
- `currency` (string, optional)
- `in_stock` (boolean | null, optional)
- `offer_id` (string | null, optional): Sears's id of the offer the page shows.
- `clearance` (boolean | null, optional)
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `deal_label` (string | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `offer_count` (number | null, optional): Number of offers of this product.
- `model_number` (string | null, optional)
- `review_count` (number | null, optional)
- `free_shipping` (boolean | null, optional)
- `regular_price` (number | null, optional): Price before the discount, in USD, when the page shows one.
- `specifications` (array, optional)
- `savings_percent` (string | null, optional): As the page writes it.
- `rating_histogram` (object | null, optional): Number of ratings per star.
- `shipping_options` (array, optional)
- `delivery_estimate` (string | null, optional): Promised date as the site gives it (MM/DD/YYYY), for the default ZIP of the page.
- `recommended_ratio` (number | null, optional): Share of reviewers who recommend the product, 0 to 1.
- `short_description` (string | null, optional)
- `available_quantity` (number | null, optional)
- `regular_price_label` (string | null, optional)

## FAQ

### What does "Get Sears product" do?

Get one Sears product from its URL or its product id (as search-products returns them). Returns its title, brand, model number, UPC, price in USD with the price as shown, the regular price and savings when discounted, sale, clearance and deal flags, stock, available quantity, delivery estimate and shipping options for the page's default ZIP, the seller and the number of offers, breadcrumb, all pictures, short and full description, specifications by group, the options of a product with variants (size, colour) with their values, and its reviews: average rating, review count, share of reviewers who recommend it, the ratings per star and the first page of reviews (up to 10). A product id that Sears does not know fails with an error that says so.

### How do I automatically get Sears product on sears.com?

Ask an AI agent connected to Reduck to run reduck/sears.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/get-product

### Is there a sears.com API to get Sears product?

You do not need one. "Get Sears product" drives the real sears.com pages in a browser, so it works whether or not sears.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, upc, url, brand, price, title, images, rating, seller, on_sale, options, reviews, savings, currency, in_stock, offer_id, clearance, image_url, requested, breadcrumb, deal_label, price_text, description, offer_count, model_number, review_count, free_shipping, regular_price, specifications, savings_percent, rating_histogram, shipping_options, delivery_estimate, recommended_ratio, short_description, available_quantity, regular_price_label.

### Do I need to be logged in to sears.com?

No. It only uses pages of sears.com that are reachable without signing in.

### Does it change anything on sears.com, or only read data?

It only reads. It looks things up on sears.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sears.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sears.com/get-product
