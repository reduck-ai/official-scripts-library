# Get ASUS US product reviews

Automatically get ASUS US product reviews on asus.com. Read the customer reviews of one www.asus.com/us product, as its reviews section shows them, 6 per page: the average rating, review count, rating distribution and recommended count, then each review's id, rating, title, text, author nickname, location, date, recommendation, badges (for example verified purchaser), helpful votes, secondary ratings (quality, ease of use…), context answers, photos, the product variant reviewed, the source of a syndicated review, and ASUS responses. Takes the product URL (from search-products or get-product), a page and a sort (most recent by default). A product with no review returns reviews empty. ROG products (rog.asus.com) are another site and are refused.

- Site: asus.com
- Address: `reduck/asus.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asus.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product-reviews
```

## Input

- `url` (string, required): The product page URL on www.asus.com/us, for example the url of a search-products item.
- `page` (integer, optional): Page of reviews, 6 each. has_next_page says when to stop.
- `sort` (string, optional): Order of the reviews, as the reviews section offers it.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required)
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `total_count` (integer | null, optional)
- `product_name` (string | null, optional)
- `review_count` (integer | null, optional)
- `average_rating` (number | null, optional)
- `recommended_count` (integer | null, optional)
- `rating_distribution` (array, optional)

## FAQ

### What does "Get ASUS US product reviews" do?

Read the customer reviews of one www.asus.com/us product, as its reviews section shows them, 6 per page: the average rating, review count, rating distribution and recommended count, then each review's id, rating, title, text, author nickname, location, date, recommendation, badges (for example verified purchaser), helpful votes, secondary ratings (quality, ease of use…), context answers, photos, the product variant reviewed, the source of a syndicated review, and ASUS responses. Takes the product URL (from search-products or get-product), a page and a sort (most recent by default). A product with no review returns reviews empty. ROG products (rog.asus.com) are another site and are refused.

### How do I automatically get ASUS US product reviews on asus.com?

Ask an AI agent connected to Reduck to run reduck/asus.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product-reviews

### Is there a asus.com API to get ASUS US product reviews?

You do not need one. "Get ASUS US product reviews" drives the real asus.com pages in a browser, so it works whether or not asus.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: page, sort.

### What does it return?

It returns url, page, sort, reviews, product_id, total_count, product_name, review_count, has_next_page, average_rating, recommended_count, rating_distribution.

### Do I need to be logged in to asus.com?

No. It only uses pages of asus.com that are reachable without signing in.

### Does it change anything on asus.com, or only read data?

It only reads. It looks things up on asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asus.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asus.com/get-product-reviews
