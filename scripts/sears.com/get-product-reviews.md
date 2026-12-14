# Get Sears product reviews

Automatically get Sears product reviews on sears.com. Get the customer reviews of one Sears product from its URL or product id (as search-products returns them), 10 a page, newest first, as the product page's review panel pages them. Each review has its id, rating, headline, comments, bottom line, author nickname and location as the reviewer gave them, date, verified-buyer flag and helpful votes. Also returns the average rating, the review count, the share of reviewers who recommend the product, the ratings per star, the number of pages and whether a next page exists (pass page to continue). A product with no review returns an empty list; an id Sears does not know fails with an error that says so.

- Site: sears.com
- Address: `reduck/sears.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sears.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sears.com/get-product-reviews
```

## Input

- `product` (string, required): The product's URL on sears.com, or its id (for example A114554744), as search-products returns them.
- `page` (integer, optional): Page of 10 reviews, from 1. Continue while has_next_page is true.

## Output

- `page` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required)
- `review_count` (integer, required)
- `has_next_page` (boolean, required)
- `rating` (number | null, optional): Average stars out of 5; null with no review.
- `total_pages` (integer | null, optional)
- `rating_histogram` (object | null, optional)
- `recommended_ratio` (number | null, optional): Share of reviewers who recommend the product, 0 to 1.

## FAQ

### What does "Get Sears product reviews" do?

Get the customer reviews of one Sears product from its URL or product id (as search-products returns them), 10 a page, newest first, as the product page's review panel pages them. Each review has its id, rating, headline, comments, bottom line, author nickname and location as the reviewer gave them, date, verified-buyer flag and helpful votes. Also returns the average rating, the review count, the share of reviewers who recommend the product, the ratings per star, the number of pages and whether a next page exists (pass page to continue). A product with no review returns an empty list; an id Sears does not know fails with an error that says so.

### How do I automatically get Sears product reviews on sears.com?

Ask an AI agent connected to Reduck to run reduck/sears.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/get-product-reviews

### Is there a sears.com API to get Sears product reviews?

You do not need one. "Get Sears product reviews" drives the real sears.com pages in a browser, so it works whether or not sears.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page.

### What does it return?

It returns page, rating, reviews, product_id, total_pages, review_count, has_next_page, rating_histogram, recommended_ratio.

### Do I need to be logged in to sears.com?

No. It only uses pages of sears.com that are reachable without signing in.

### Does it change anything on sears.com, or only read data?

It only reads. It looks things up on sears.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sears.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sears.com/get-product-reviews
