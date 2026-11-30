# Get YETI Germany product reviews

Automatically get YETI Germany product reviews on de.yeti.com. Read one page of the customer reviews of a YETI Germany product (de.yeti.com), 8 at a time as the site loads them, sorted most helpful, newest, oldest, highest or lowest rated, optionally only one star rating or only reviews with photos or videos. Each review gives its rating, title, text, pros, cons, author, location, date, language, recommendation, helpful votes, badges, photos, videos and the YETI site it was first posted on (reviews from other YETI stores are shown too, in their own language). Also the product's average rating and rating distribution for the filters, total count and page count. A product id the store has no reviews product for fails with an error that says so. Works on a managed browser without a proxy.

- Site: de.yeti.com
- Address: `reduck/de.yeti.com/get-product-reviews`
- Updated: 2026-11-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/de.yeti.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/de.yeti.com/get-product-reviews
```

## Input

- `product_id` (string, required): The product's review id, review_product_id of Get YETI Germany product (for example R20Tumbler). Every color and size of a product shares it.
- `page` (integer, optional): Result page, 8 reviews a page. Stop when has_next_page is false.
- `sort` (string, optional)
- `rating` (integer, optional): Only the reviews with this star rating.
- `with_media` (boolean, optional): Only the reviews with photos or videos.

## Output

- `page` (integer, required)
- `reviews` (array, required): The reviews of the page. Empty when no review matches.
- `product_id` (string, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Number of reviews for the filters.
- `sort` (string, optional)
- `rating` (number | null, optional): Average rating out of 5 of the reviews for the filters.
- `product_name` (string | null, optional)
- `rating_distribution` (object, optional): Number of reviews per star, e.g. {"5_star": 985}.

## FAQ

### What does "Get YETI Germany product reviews" do?

Read one page of the customer reviews of a YETI Germany product (de.yeti.com), 8 at a time as the site loads them, sorted most helpful, newest, oldest, highest or lowest rated, optionally only one star rating or only reviews with photos or videos. Each review gives its rating, title, text, pros, cons, author, location, date, language, recommendation, helpful votes, badges, photos, videos and the YETI site it was first posted on (reviews from other YETI stores are shown too, in their own language). Also the product's average rating and rating distribution for the filters, total count and page count. A product id the store has no reviews product for fails with an error that says so. Works on a managed browser without a proxy.

### How do I automatically get YETI Germany product reviews on de.yeti.com?

Ask an AI agent connected to Reduck to run reduck/de.yeti.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/de.yeti.com/get-product-reviews

### Is there a de.yeti.com API to get YETI Germany product reviews?

You do not need one. "Get YETI Germany product reviews" drives the real de.yeti.com pages in a browser, so it works whether or not de.yeti.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: page, sort, rating, with_media.

### What does it return?

It returns page, sort, rating, reviews, product_id, total_pages, product_name, has_next_page, total_results, rating_distribution.

### Do I need to be logged in to de.yeti.com?

No. It only uses pages of de.yeti.com that are reachable without signing in.

### Does it change anything on de.yeti.com, or only read data?

It only reads. It looks things up on de.yeti.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/de.yeti.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/de.yeti.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/de.yeti.com/get-product-reviews
