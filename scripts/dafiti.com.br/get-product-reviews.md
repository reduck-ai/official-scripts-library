# Get Dafiti product reviews

Automatically get Dafiti product reviews on dafiti.com.br. Read the reviews of one product of dafiti.com.br (Dafiti Brazil) by its sku, as Search Dafiti products and Get Dafiti product return it, one page at a time, newest first. Returns the average rating, the review count, the count for each number of stars, and for each review its stars, title, text, author, date, whether the buyer recommends the product, and their photos. A product without reviews, or a sku that Dafiti's reviews do not know, returns an empty list with a null rating. A page after the last one returns an empty list.

- Site: dafiti.com.br
- Address: `reduck/dafiti.com.br/get-product-reviews`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dafiti.com.br/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/get-product-reviews
```

## Input

- `sku` (string, required): The sku of the product, for example NI288SHM88BFR.
- `page` (integer, optional): Page of reviews.
- `per_page` (integer, optional): Reviews a page.

## Output

- `sku` (string, required)
- `page` (integer, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `reviews` (array, required)
- `review_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `rating_breakdown` (object | null, required)

## FAQ

### What does "Get Dafiti product reviews" do?

Read the reviews of one product of dafiti.com.br (Dafiti Brazil) by its sku, as Search Dafiti products and Get Dafiti product return it, one page at a time, newest first. Returns the average rating, the review count, the count for each number of stars, and for each review its stars, title, text, author, date, whether the buyer recommends the product, and their photos. A product without reviews, or a sku that Dafiti's reviews do not know, returns an empty list with a null rating. A page after the last one returns an empty list.

### How do I automatically get Dafiti product reviews on dafiti.com.br?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/get-product-reviews

### Is there a dafiti.com.br API to get Dafiti product reviews?

You do not need one. "Get Dafiti product reviews" drives the real dafiti.com.br pages in a browser, so it works whether or not dafiti.com.br offers an API for this.

### What information do I need to provide?

Required: sku. Optional: page, per_page.

### What does it return?

It returns sku, page, rating, reviews, review_count, has_next_page, rating_breakdown.

### Do I need to be logged in to dafiti.com.br?

No. It only uses pages of dafiti.com.br that are reachable without signing in.

### Does it change anything on dafiti.com.br, or only read data?

It only reads. It looks things up on dafiti.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dafiti.com.br/get-product-reviews
