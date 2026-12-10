# Get BuyDig product reviews

Automatically get BuyDig product reviews on buydig.com. Read the customer reviews of one BuyDig.com product, one page of 10 at a time, newest first as the product page shows them, from its SKU or URL. Returns the average rating, the rating and review counts, the star histogram and the share that recommend it, then each review's id, rating, headline, text, author nickname, location, date, source (native or syndicated from the brand), verified badges and helpful votes. Pass page to read further; has_next_page says when to stop. A product with no review returns an empty list.

- Site: buydig.com
- Address: `reduck/buydig.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buydig.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buydig.com/get-product-reviews
```

## Input

- `sku` (string, optional): BuyDig's item code, as get-product and search-products return it. Use it or url.
- `url` (string, optional)
- `page` (integer, optional): Review page, from 1 (10 reviews a page).

## Output

- `sku` (string, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `pages_total` (integer | null, optional)
- `rating_count` (integer | null, optional)
- `review_count` (integer | null, optional)
- `average_rating` (number | null, optional)
- `rating_histogram` (array | null, optional): Counts of 1 to 5 stars, in that order.
- `recommended_ratio` (number | null, optional): Share of reviewers who would recommend it, 0 to 1.

## FAQ

### What does "Get BuyDig product reviews" do?

Read the customer reviews of one BuyDig.com product, one page of 10 at a time, newest first as the product page shows them, from its SKU or URL. Returns the average rating, the rating and review counts, the star histogram and the share that recommend it, then each review's id, rating, headline, text, author nickname, location, date, source (native or syndicated from the brand), verified badges and helpful votes. Pass page to read further; has_next_page says when to stop. A product with no review returns an empty list.

### How do I automatically get BuyDig product reviews on buydig.com?

Ask an AI agent connected to Reduck to run reduck/buydig.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/get-product-reviews

### Is there a buydig.com API to get BuyDig product reviews?

You do not need one. "Get BuyDig product reviews" drives the real buydig.com pages in a browser, so it works whether or not buydig.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, page.

### What does it return?

It returns sku, page, reviews, pages_total, rating_count, review_count, has_next_page, average_rating, rating_histogram, recommended_ratio.

### Do I need to be logged in to buydig.com?

No. It only uses pages of buydig.com that are reachable without signing in.

### Does it change anything on buydig.com, or only read data?

It only reads. It looks things up on buydig.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buydig.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buydig.com/get-product-reviews
