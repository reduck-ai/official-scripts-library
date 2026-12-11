# Get LG US product reviews

Automatically get LG US product reviews on lg.com. Read the customer reviews of one product of the LG US store (lg.com/us) from its page URL, one page at a time: each review's id, rating, title, text, date, reviewer nickname, recommendation, helpful votes, photos and the site's badges, plus the product's rating summary (average, review count, count per star). Sorts as the page offers (highest rating first by default, lowest rating, newest, oldest, most helpful). Pass next_offset back as offset for the next page; it is null on the last page. A product with no review returns reviews empty.

- Site: lg.com
- Address: `reduck/lg.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lg.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lg.com/get-product-reviews
```

## Input

- `url` (string, required): URL of the product page on www.lg.com/us, as search-products or get-product return it.
- `sort` (string, optional): rating_desc (the page's default), rating_asc, newest, oldest, most_helpful.
- `limit` (integer, optional): Reviews per page, up to 100.
- `offset` (integer, optional): next_offset of the previous page; 0 for the first.

## Output

- `url` (string, required)
- `offset` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required)
- `next_offset` (integer | null, required)
- `total_results` (integer, required): Number of reviews this list pages through.
- `model` (string | null, optional)
- `review_count` (integer | null, optional): All reviews of the product, with ratings-only ones.
- `average_rating` (number | null, optional)
- `rating_distribution` (object, optional)

## FAQ

### What does "Get LG US product reviews" do?

Read the customer reviews of one product of the LG US store (lg.com/us) from its page URL, one page at a time: each review's id, rating, title, text, date, reviewer nickname, recommendation, helpful votes, photos and the site's badges, plus the product's rating summary (average, review count, count per star). Sorts as the page offers (highest rating first by default, lowest rating, newest, oldest, most helpful). Pass next_offset back as offset for the next page; it is null on the last page. A product with no review returns reviews empty.

### How do I automatically get LG US product reviews on lg.com?

Ask an AI agent connected to Reduck to run reduck/lg.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/get-product-reviews

### Is there a lg.com API to get LG US product reviews?

You do not need one. "Get LG US product reviews" drives the real lg.com pages in a browser, so it works whether or not lg.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: sort, limit, offset.

### What does it return?

It returns url, model, offset, reviews, product_id, next_offset, review_count, total_results, average_rating, rating_distribution.

### Do I need to be logged in to lg.com?

No. It only uses pages of lg.com that are reachable without signing in.

### Does it change anything on lg.com, or only read data?

It only reads. It looks things up on lg.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lg.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lg.com/get-product-reviews
