# Get Epson US product reviews

Automatically get Epson US product reviews on epson.com. Read every published review of one product of the Epson US store (epson.com), from its URL or SKU as get-product takes them: each review's id, title, star rating, date and text, with the product's average rating and the review count the store states (the count can be a little higher than the reviews it publishes). The store gives all of them in one answer, so there is no paging. A product with no review, such as a paper SKU, returns an empty list. An unknown SKU is refused.

- Site: epson.com
- Address: `reduck/epson.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epson.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epson.com/get-product-reviews
```

## Input

- `sku` (string, optional): The Epson product code (for example C11CL73201). Used when url is not given.
- `url` (string, optional): The product page on epson.com, as url in get-product or search-products.

## Output

- `sku` (string, required)
- `reviews` (array, required): Every review the store publishes for the product, newest first as the store orders them.
- `url` (string | null, optional)
- `name` (string | null, optional)
- `rating` (number | null, optional): Average stars out of 5; null when the product has no review.
- `review_count` (integer | null, optional): The number of reviews the store states; null when the product has no review page.

## FAQ

### What does "Get Epson US product reviews" do?

Read every published review of one product of the Epson US store (epson.com), from its URL or SKU as get-product takes them: each review's id, title, star rating, date and text, with the product's average rating and the review count the store states (the count can be a little higher than the reviews it publishes). The store gives all of them in one answer, so there is no paging. A product with no review, such as a paper SKU, returns an empty list. An unknown SKU is refused.

### How do I automatically get Epson US product reviews on epson.com?

Ask an AI agent connected to Reduck to run reduck/epson.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/get-product-reviews

### Is there a epson.com API to get Epson US product reviews?

You do not need one. "Get Epson US product reviews" drives the real epson.com pages in a browser, so it works whether or not epson.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, rating, reviews, review_count.

### Do I need to be logged in to epson.com?

No. It only uses pages of epson.com that are reachable without signing in.

### Does it change anything on epson.com, or only read data?

It only reads. It looks things up on epson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epson.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epson.com/get-product-reviews
