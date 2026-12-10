# Get BenQ US product reviews

Automatically get BenQ US product reviews on benq.com. Read the customer reviews of one product of the BenQ US store (benq.com/en-us), one page of the page's review widget at a time (10 reviews, newest first), from the URL of the product page as list_deals, search-products and get-product take it. Returns each review's rating, title, text, author, date and helpful votes, with the product's average rating, review count, total_pages and has_next_page. A page past the last returns no review. A product the US store does not sell online is refused.

- Site: benq.com
- Address: `reduck/benq.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/benq.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/benq.com/get-product-reviews
```

## Input

- `url` (string, required): The URL of a benq.com/en-us product page (or its buy page), for example https://www.benq.com/en-us/monitor/gaming/ex2710q.html.
- `page` (integer, optional): The page of reviews, from 1. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required): The reviews of this page, newest first. Empty past the last page.
- `total_pages` (integer, required)
- `review_count` (integer, required)
- `has_next_page` (boolean, required)
- `sku` (string | null, optional)
- `rating` (number | null, optional): Average rating out of 5. Null when no one rated it.
- `per_page` (integer | null, optional)

## FAQ

### What does "Get BenQ US product reviews" do?

Read the customer reviews of one product of the BenQ US store (benq.com/en-us), one page of the page's review widget at a time (10 reviews, newest first), from the URL of the product page as list_deals, search-products and get-product take it. Returns each review's rating, title, text, author, date and helpful votes, with the product's average rating, review count, total_pages and has_next_page. A page past the last returns no review. A product the US store does not sell online is refused.

### How do I automatically get BenQ US product reviews on benq.com?

Ask an AI agent connected to Reduck to run reduck/benq.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/get-product-reviews

### Is there a benq.com API to get BenQ US product reviews?

You do not need one. "Get BenQ US product reviews" drives the real benq.com pages in a browser, so it works whether or not benq.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: page.

### What does it return?

It returns sku, url, page, rating, reviews, per_page, total_pages, review_count, has_next_page.

### Do I need to be logged in to benq.com?

No. It only uses pages of benq.com that are reachable without signing in.

### Does it change anything on benq.com, or only read data?

It only reads. It looks things up on benq.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/benq.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/benq.com/get-product-reviews
