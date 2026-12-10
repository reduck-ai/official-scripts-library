# Get CDW product reviews

Automatically get CDW product reviews on cdw.com. Get the customer reviews of one CDW (cdw.com, US) product from its link or CDW product code, 8 per page as the product page loads them, optionally only those of one star rating. Returns the total review count, the average rating, the count per star, and each review's title, text, rating, reviewer nickname, date, whether it was incentivized and the site it was syndicated from. Pass next_page back as page for the next reviews; it is null on the last page. A product with no review returns an empty list.

- Site: cdw.com
- Address: `reduck/cdw.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdw.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdw.com/get-product-reviews
```

## Input

- `product` (string, required): The product link (https://www.cdw.com/product/<name>/<code>) or the CDW product code.
- `page` (integer, optional): The page of 8 reviews, from 1; next_page of the previous call.
- `rating` (integer, optional): Only the reviews with this many stars.

## Output

- `reviews` (array, required)
- `next_page` (integer | null, required)
- `product_code` (string, required)
- `page` (integer, optional)
- `ratings` (array, optional)
- `max_rating` (integer | null, optional)
- `total_reviews` (integer | null, optional)
- `average_rating` (number | null, optional)

## FAQ

### What does "Get CDW product reviews" do?

Get the customer reviews of one CDW (cdw.com, US) product from its link or CDW product code, 8 per page as the product page loads them, optionally only those of one star rating. Returns the total review count, the average rating, the count per star, and each review's title, text, rating, reviewer nickname, date, whether it was incentivized and the site it was syndicated from. Pass next_page back as page for the next reviews; it is null on the last page. A product with no review returns an empty list.

### How do I automatically get CDW product reviews on cdw.com?

Ask an AI agent connected to Reduck to run reduck/cdw.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/get-product-reviews

### Is there a cdw.com API to get CDW product reviews?

You do not need one. "Get CDW product reviews" drives the real cdw.com pages in a browser, so it works whether or not cdw.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page, rating.

### What does it return?

It returns page, ratings, reviews, next_page, max_rating, product_code, total_reviews, average_rating.

### Do I need to be logged in to cdw.com?

No. It only uses pages of cdw.com that are reachable without signing in.

### Does it change anything on cdw.com, or only read data?

It only reads. It looks things up on cdw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdw.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdw.com/get-product-reviews
