# Get Abt product reviews

Automatically get Abt product reviews on abt.com. Read the customer reviews of one Abt (abt.com) product, 8 per page as the site shows them, with the site's sort orders (Abt customer reviews first, most relevant, most helpful, highest or lowest rating, most recent), a star filter, a keyword search and filters for reviews with photos or videos. Returns the product's overall rating, review count, star counts and recommendation line, the page, total pages and the number of reviews that match, a next_page to pass back as page, and each review's id, title, text, star rating, date as the site writes it (for example "2 days ago"), author, location, sub-ratings, whether it recommends the product, the verified-customer mark, the site it was first posted on, helpful votes, photos and the brand's response. A product with no reviews returns an empty list; an unknown product id is refused.

- Site: abt.com
- Address: `reduck/abt.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product-reviews
```

## Input

- `product_id` (string, required): Abt product id, as in /p/<id>.html (from search-products, list_deals or get-product).
- `page` (integer, optional): Page of reviews, 8 per page. next_page says when to stop.
- `sort` (string, optional): abt (Abt customer reviews first, the site's default), relevant, helpful, rating-desc (highest first), rating-asc (lowest first), recent.
- `rating` (integer, optional): Only reviews with this many stars.
- `search` (string, optional): Only reviews that contain this text.
- `with_photos` (boolean, optional): Only reviews with photos.
- `with_videos` (boolean, optional): Only reviews with videos.

## Output

- `url` (string, required): The reviews page read.
- `page` (integer, required)
- `reviews` (array, required)
- `next_page` (integer | null, required): Pass as page for the next reviews; null on the last page.
- `product_id` (string, required)
- `star_counts` (object, optional): Number of reviews per star, keyed 1 to 5.
- `total_pages` (integer | null, optional)
- `review_count` (integer | null, optional): All reviews of the product.
- `product_title` (string | null, optional)
- `overall_rating` (number | null, optional): Average stars out of 5 of all reviews.
- `recommend_text` (string | null, optional): The recommendation line as the site writes it.
- `matching_reviews` (integer | null, optional): The reviews that match the filters.

## FAQ

### What does "Get Abt product reviews" do?

Read the customer reviews of one Abt (abt.com) product, 8 per page as the site shows them, with the site's sort orders (Abt customer reviews first, most relevant, most helpful, highest or lowest rating, most recent), a star filter, a keyword search and filters for reviews with photos or videos. Returns the product's overall rating, review count, star counts and recommendation line, the page, total pages and the number of reviews that match, a next_page to pass back as page, and each review's id, title, text, star rating, date as the site writes it (for example "2 days ago"), author, location, sub-ratings, whether it recommends the product, the verified-customer mark, the site it was first posted on, helpful votes, photos and the brand's response. A product with no reviews returns an empty list; an unknown product id is refused.

### How do I automatically get Abt product reviews on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product-reviews

### Is there a abt.com API to get Abt product reviews?

You do not need one. "Get Abt product reviews" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: page, sort, rating, search, with_photos, with_videos.

### What does it return?

It returns url, page, reviews, next_page, product_id, star_counts, total_pages, review_count, product_title, overall_rating, recommend_text, matching_reviews.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It only reads. It looks things up on abt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/get-product-reviews
