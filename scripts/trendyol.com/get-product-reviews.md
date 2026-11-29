# Get Trendyol product reviews

Automatically get Trendyol product reviews on trendyol.com. Fetch the customer reviews of one Trendyol Turkey (trendyol.com) product, 20 at a time, by its id (the product_id of Search Trendyol products) or its trendyol.com product link. Takes Trendyol's sort orders and a star filter. Returns the product's rating summary (average, rating count, comment count, count per star), page, total_pages, has_next_page and reviews (id, rating, text, author, date, seller, likes, images). Only ratings with a written comment are listed. Review text is in Turkish, as written; author names are masked by Trendyol. When nothing matches the star filter, reviews is empty.

- Site: trendyol.com
- Address: `reduck/trendyol.com/get-product-reviews`
- Updated: 2026-11-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trendyol.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trendyol.com/get-product-reviews
```

## Input

- `product` (string, required): The Trendyol product id (the product_id of Search Trendyol products) or a trendyol.com product link.
- `page` (integer, optional): Review page, 20 reviews a page. has_next_page says when to stop.
- `sort` (string, optional): recommended (Trendyol's default), newest, oldest, rating_asc (lowest rating first), rating_desc (highest rating first).
- `rating` (integer, optional): Only reviews with this many stars.

## Output

- `page` (integer, required)
- `product` (object, required)
- `reviews` (array, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `matching_reviews` (integer | null, optional): Number of written reviews that match the star filter.

## FAQ

### What does "Get Trendyol product reviews" do?

Fetch the customer reviews of one Trendyol Turkey (trendyol.com) product, 20 at a time, by its id (the product_id of Search Trendyol products) or its trendyol.com product link. Takes Trendyol's sort orders and a star filter. Returns the product's rating summary (average, rating count, comment count, count per star), page, total_pages, has_next_page and reviews (id, rating, text, author, date, seller, likes, images). Only ratings with a written comment are listed. Review text is in Turkish, as written; author names are masked by Trendyol. When nothing matches the star filter, reviews is empty.

### How do I automatically get Trendyol product reviews on trendyol.com?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/get-product-reviews

### Is there a trendyol.com API to get Trendyol product reviews?

You do not need one. "Get Trendyol product reviews" drives the real trendyol.com pages in a browser, so it works whether or not trendyol.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page, sort, rating.

### What does it return?

It returns page, product, reviews, total_pages, has_next_page, matching_reviews.

### Do I need to be logged in to trendyol.com?

No. It only uses pages of trendyol.com that are reachable without signing in.

### Does it change anything on trendyol.com, or only read data?

It only reads. It looks things up on trendyol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trendyol.com/get-product-reviews
