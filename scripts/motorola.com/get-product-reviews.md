# Get Motorola US product reviews

Automatically get Motorola US product reviews on motorola.com. Read the customer reviews of one product of Motorola's US store (motorola.com/us) from its product URL (as search-products, list_deals and get-product take it), 30 at a time, in one of the site's orders (most recent, most relevant, most helpful, highest or lowest rating), optionally only the reviews with a given number of stars. Returns the average rating, review count and star distribution, then each review with its title, text, stars, author nickname, location, date, whether the author recommends the product, helpful votes, the detailed ratings (camera, battery...), photos and Motorola's replies, plus total_results and next_offset: pass next_offset back as offset for the next 30, until it is null. A product with no review returns an empty list.

- Site: motorola.com
- Address: `reduck/motorola.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/motorola.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/motorola.com/get-product-reviews
```

## Input

- `url` (string, required): A Motorola US product URL, e.g. https://www.motorola.com/us/en/p/phones/razr/razr-ultra/pmipmhn40ms?pn=PB770067US. All colours of a product share their reviews.
- `sort` (string, optional): The order of the site's sort menu.
- `offset` (integer, optional): How many reviews to skip: 0 for the first page, then next_offset of the previous call.
- `rating` (integer, optional): Only the reviews with this number of stars (the site's star filter). Omit for all.

## Output

- `url` (string, required)
- `reviews` (array, required)
- `product_id` (string, required): The id the site's reviews use for this product (shared by its colours).
- `sort` (string, optional)
- `limit` (integer, optional)
- `offset` (integer, optional)
- `rating` (number | null, optional): Out of 5, rounded to one decimal as the page shows it.
- `next_offset` (integer | null, optional): Pass as offset for the next page; null after the last one.
- `review_count` (integer | null, optional)
- `rating_filter` (integer | null, optional)
- `total_results` (integer, optional): Reviews that match the star filter (with text; ratings without text are not listed by the site).
- `rating_distribution` (array, optional)

## FAQ

### What does "Get Motorola US product reviews" do?

Read the customer reviews of one product of Motorola's US store (motorola.com/us) from its product URL (as search-products, list_deals and get-product take it), 30 at a time, in one of the site's orders (most recent, most relevant, most helpful, highest or lowest rating), optionally only the reviews with a given number of stars. Returns the average rating, review count and star distribution, then each review with its title, text, stars, author nickname, location, date, whether the author recommends the product, helpful votes, the detailed ratings (camera, battery...), photos and Motorola's replies, plus total_results and next_offset: pass next_offset back as offset for the next 30, until it is null. A product with no review returns an empty list.

### How do I automatically get Motorola US product reviews on motorola.com?

Ask an AI agent connected to Reduck to run reduck/motorola.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/get-product-reviews

### Is there a motorola.com API to get Motorola US product reviews?

You do not need one. "Get Motorola US product reviews" drives the real motorola.com pages in a browser, so it works whether or not motorola.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: sort, offset, rating.

### What does it return?

It returns url, sort, limit, offset, rating, reviews, product_id, next_offset, review_count, rating_filter, total_results, rating_distribution.

### Do I need to be logged in to motorola.com?

No. It only uses pages of motorola.com that are reachable without signing in.

### Does it change anything on motorola.com, or only read data?

It only reads. It looks things up on motorola.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/motorola.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/motorola.com/get-product-reviews
