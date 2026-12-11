# Get Focus Camera product reviews

Automatically get Focus Camera product reviews on focuscamera.com. Get the customer reviews of one Focus Camera (focuscamera.com) product from its link or handle (as search-products and get-product return them), as the product page's review widget loads them: all of them at once, newest first, from both of the site's review sources. Each review has its id, source, rating, title, text, author and location as the reviewer gave them, date, verified and recommended flags and photos. Also returns the average rating, the review count and the number of ratings per star. complete is false when the site states more reviews than it sent. A product with no review returns an empty list.

- Site: focuscamera.com
- Address: `reduck/focuscamera.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/focuscamera.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/get-product-reviews
```

## Input

- `product` (string, required): Link of a Focus Camera product page (https://focuscamera.com/products/<handle>) or its handle.

## Output

- `url` (string, required)
- `handle` (string, required)
- `reviews` (array, required)
- `complete` (boolean, required): False when the site states more reviews than it sent.
- `product_id` (string, required)
- `review_count` (integer, required)
- `rating` (number | null, optional): Average stars out of 5; null with no review.
- `rating_histogram` (object, optional)

## FAQ

### What does "Get Focus Camera product reviews" do?

Get the customer reviews of one Focus Camera (focuscamera.com) product from its link or handle (as search-products and get-product return them), as the product page's review widget loads them: all of them at once, newest first, from both of the site's review sources. Each review has its id, source, rating, title, text, author and location as the reviewer gave them, date, verified and recommended flags and photos. Also returns the average rating, the review count and the number of ratings per star. complete is false when the site states more reviews than it sent. A product with no review returns an empty list.

### How do I automatically get Focus Camera product reviews on focuscamera.com?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/get-product-reviews

### Is there a focuscamera.com API to get Focus Camera product reviews?

You do not need one. "Get Focus Camera product reviews" drives the real focuscamera.com pages in a browser, so it works whether or not focuscamera.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, handle, rating, reviews, complete, product_id, review_count, rating_histogram.

### Do I need to be logged in to focuscamera.com?

No. It only uses pages of focuscamera.com that are reachable without signing in.

### Does it change anything on focuscamera.com, or only read data?

It only reads. It looks things up on focuscamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/focuscamera.com/get-product-reviews
