# Get Acer US store product reviews

Automatically get Acer US store product reviews on acer.com. Read the customer reviews of one Acer US store product (store.acer.com/en-us) from its part number (sku, as search-products returns it), 8 per page: the average rating, review count and rating distribution, then each review's id, rating, title, text, author nickname, location, date, recommendation, badges, helpful votes, photos and Acer responses. Takes a page and a sort (most recent by default). A product with no review returns reviews empty; an unknown part number is refused.

- Site: acer.com
- Address: `reduck/acer.com/get-product-reviews`
- Updated: 2026-12-09 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product-reviews
```

## Input

- `sku` (string, required): The product's part number, for example UM.HX2AA.201 (sku of search-products).
- `page` (integer, optional): Page of reviews, 8 each. has_next_page says when to stop.
- `sort` (string, optional): Order of the reviews.

## Output

- `sku` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `url` (string | null, optional)
- `sort` (string, optional)
- `total_count` (integer | null, optional)
- `product_name` (string | null, optional)
- `review_count` (integer | null, optional)
- `average_rating` (number | null, optional)
- `rating_distribution` (array, optional)

## FAQ

### What does "Get Acer US store product reviews" do?

Read the customer reviews of one Acer US store product (store.acer.com/en-us) from its part number (sku, as search-products returns it), 8 per page: the average rating, review count and rating distribution, then each review's id, rating, title, text, author nickname, location, date, recommendation, badges, helpful votes, photos and Acer responses. Takes a page and a sort (most recent by default). A product with no review returns reviews empty; an unknown part number is refused.

### How do I automatically get Acer US store product reviews on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product-reviews

### Is there a acer.com API to get Acer US store product reviews?

You do not need one. "Get Acer US store product reviews" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Required: sku. Optional: page, sort.

### What does it return?

It returns sku, url, page, sort, reviews, total_count, product_name, review_count, has_next_page, average_rating, rating_distribution.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It only reads. It looks things up on acer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/get-product-reviews
