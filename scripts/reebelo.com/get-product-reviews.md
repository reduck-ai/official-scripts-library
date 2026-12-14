# Get Reebelo US product reviews

Automatically get Reebelo US product reviews on reebelo.com. Get the customer reviews of a Reebelo US product (reebelo.com) from its URL or its SKU id, newest first, 4 at a time as the product page loads them: each review's rating, title, text, date and author, plus the rating, review count and star percentages of the model. Reviews belong to the model, so every option of a product has the same reviews. Pass next_offset back as offset for the next 4; it is null after the last one. A product with no review returns an empty list.

- Site: reebelo.com
- Address: `reduck/reebelo.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reebelo.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reebelo.com/get-product-reviews
```

## Input

- `id` (string, optional): The SKU id (sku-…) from search-products or list_deals, used when url is not given.
- `url` (string, optional): The product page URL, https://reebelo.com/collections/<product>?skuId=<id>, as search-products, list_deals and get-product return it.
- `offset` (integer, optional): Number of reviews to skip; pass next_offset of the previous call. Each call returns the next 4 reviews, as the page's Load More Reviews button does.

## Output

- `id` (string, required)
- `url` (string, required)
- `reviews` (array, required)
- `next_offset` (integer | null, required): Pass as offset for the next reviews; null after the last review.
- `offset` (integer, optional)
- `rating` (number | null, optional): Out of 5.
- `product_name` (string | null, optional)
- `review_count` (integer | null, optional)
- `star_percentages` (object | null, optional)

## FAQ

### What does "Get Reebelo US product reviews" do?

Get the customer reviews of a Reebelo US product (reebelo.com) from its URL or its SKU id, newest first, 4 at a time as the product page loads them: each review's rating, title, text, date and author, plus the rating, review count and star percentages of the model. Reviews belong to the model, so every option of a product has the same reviews. Pass next_offset back as offset for the next 4; it is null after the last one. A product with no review returns an empty list.

### How do I automatically get Reebelo US product reviews on reebelo.com?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/get-product-reviews

### Is there a reebelo.com API to get Reebelo US product reviews?

You do not need one. "Get Reebelo US product reviews" drives the real reebelo.com pages in a browser, so it works whether or not reebelo.com offers an API for this.

### What information do I need to provide?

Optional: id, url, offset.

### What does it return?

It returns id, url, offset, rating, reviews, next_offset, product_name, review_count, star_percentages.

### Do I need to be logged in to reebelo.com?

No. It only uses pages of reebelo.com that are reachable without signing in.

### Does it change anything on reebelo.com, or only read data?

It only reads. It looks things up on reebelo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reebelo.com/get-product-reviews
