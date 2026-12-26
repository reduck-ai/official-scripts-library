# Get GNC product reviews

Automatically get GNC product reviews on gnc.com. Read the customer reviews of one GNC (gnc.com) product by its product_id, the item number that Search GNC products and Get GNC product return, 10 at a time, the most recent or the most helpful first. Returns the average rating, the number of reviews, how many gave each number of stars, and for each review its rating, title, text, date, author, the variant it is about, its votes and whether it was incentivized. GNC shares the reviews of a product between its variants. total_pages says when to stop; a page past the last one returns no reviews. A product with no review, or an item number GNC does not know, returns an empty list.

- Site: gnc.com
- Address: `reduck/gnc.com/get-product-reviews`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gnc.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gnc.com/get-product-reviews
```

## Input

- `product_id` (string, required): GNC's item number, for example "350140".
- `page` (integer, optional): Page of 10 reviews, from 1.
- `sort` (string, optional): RECENT: the newest first. HELPFUL: the most helpful first.

## Output

- `page` (integer, required)
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `reviews` (array, required)
- `product_id` (string, required)
- `total_pages` (integer, required)
- `review_count` (integer | null, required)
- `rating_breakdown` (array, required)

## FAQ

### What does "Get GNC product reviews" do?

Read the customer reviews of one GNC (gnc.com) product by its product_id, the item number that Search GNC products and Get GNC product return, 10 at a time, the most recent or the most helpful first. Returns the average rating, the number of reviews, how many gave each number of stars, and for each review its rating, title, text, date, author, the variant it is about, its votes and whether it was incentivized. GNC shares the reviews of a product between its variants. total_pages says when to stop; a page past the last one returns no reviews. A product with no review, or an item number GNC does not know, returns an empty list.

### How do I automatically get GNC product reviews on gnc.com?

Ask an AI agent connected to Reduck to run reduck/gnc.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/get-product-reviews

### Is there a gnc.com API to get GNC product reviews?

You do not need one. "Get GNC product reviews" drives the real gnc.com pages in a browser, so it works whether or not gnc.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: page, sort.

### What does it return?

It returns page, rating, reviews, product_id, total_pages, review_count, rating_breakdown.

### Do I need to be logged in to gnc.com?

No. It only uses pages of gnc.com that are reachable without signing in.

### Does it change anything on gnc.com, or only read data?

It only reads. It looks things up on gnc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gnc.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gnc.com/get-product-reviews
