# Get Polk Audio product reviews

Automatically get Polk Audio product reviews on polkaudio.com. Read the reviews of one product of the Polk Audio US store (polkaudio.com/en-us), from its URL or its id (for example 300443), 50 reviews per page in the order of the page's reviews widget: rating, title, text, date, author, verified buyer, helpful votes and images, with the rating, the review count and the star distribution of the product. Pass page to read the next pages; has_next_page says when more are left.

- Site: polkaudio.com
- Address: `reduck/polkaudio.com/get-product-reviews`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/polkaudio.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/get-product-reviews
```

## Input

- `url` (string, optional): The URL of a product page of polkaudio.com/en-us, as search-products and get-product return it. Give url or product_id.
- `page` (integer, optional): The page of reviews to read, from 1. Each page holds up to 50 reviews.
- `product_id` (string, optional): The id of the product, the number at the end of its URL, for example 300443.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required)
- `review_count` (integer, required)
- `has_next_page` (boolean, required): True when a later page holds more reviews.
- `sku` (string | null, optional): The id of the variant whose reviews the widget shows.
- `rating` (number | null, optional): Average stars out of 5. Null when nobody rated it.
- `per_page` (integer, optional)
- `star_distribution` (object | null, optional): The number of reviews for each score, 1 to 5.

## FAQ

### What does "Get Polk Audio product reviews" do?

Read the reviews of one product of the Polk Audio US store (polkaudio.com/en-us), from its URL or its id (for example 300443), 50 reviews per page in the order of the page's reviews widget: rating, title, text, date, author, verified buyer, helpful votes and images, with the rating, the review count and the star distribution of the product. Pass page to read the next pages; has_next_page says when more are left.

### How do I automatically get Polk Audio product reviews on polkaudio.com?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/get-product-reviews

### Is there a polkaudio.com API to get Polk Audio product reviews?

You do not need one. "Get Polk Audio product reviews" drives the real polkaudio.com pages in a browser, so it works whether or not polkaudio.com offers an API for this.

### What information do I need to provide?

Optional: url, page, product_id.

### What does it return?

It returns sku, url, page, rating, reviews, per_page, product_id, review_count, has_next_page, star_distribution.

### Do I need to be logged in to polkaudio.com?

No. It only uses pages of polkaudio.com that are reachable without signing in.

### Does it change anything on polkaudio.com, or only read data?

It only reads. It looks things up on polkaudio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/polkaudio.com/get-product-reviews
