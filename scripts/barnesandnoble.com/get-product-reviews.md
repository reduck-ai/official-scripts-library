# Get Barnes & Noble product reviews

Automatically get Barnes & Noble product reviews on barnesandnoble.com. Get the reviews of one Barnes & Noble (barnesandnoble.com, US) product from its URL or its EAN, page after page: the average rating, the review count, the count for each star rating, and up to limit reviews (rating, title, text, author name, date, verified buyer, helpful and unhelpful votes, images), in the order of the product page. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops answering a browser that loaded many of its pages.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barnesandnoble.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product-reviews
```

## Input

- `ean` (string, optional): The 13-digit EAN (ISBN-13 for a book) of the product. Give url or ean.
- `url` (string, optional): The product URL, a barnesandnoble.com /w/ page (as get-product and search-products return it). Give url or ean.
- `limit` (integer, optional): The most reviews to return. The site gives them 8 at a time.

## Output

- `ean` (string, required)
- `url` (string, required)
- `reviews` (array, required): The reviews, in the order of the product page (highest rating first), up to limit.
- `review_count` (number, required): The number of reviews of the product.
- `rating` (number | null, optional): The average rating, from 1 to 5, or null when the product has no review.
- `rating_distribution` (object | null, optional): The number of reviews for each star rating, keyed 1 to 5. Null when the product has no review.

## FAQ

### What does "Get Barnes & Noble product reviews" do?

Get the reviews of one Barnes & Noble (barnesandnoble.com, US) product from its URL or its EAN, page after page: the average rating, the review count, the count for each star rating, and up to limit reviews (rating, title, text, author name, date, verified buyer, helpful and unhelpful votes, images), in the order of the product page. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops answering a browser that loaded many of its pages.

### How do I automatically get Barnes & Noble product reviews on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product-reviews

### Is there a barnesandnoble.com API to get Barnes & Noble product reviews?

You do not need one. "Get Barnes & Noble product reviews" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Optional: ean, url, limit.

### What does it return?

It returns ean, url, rating, reviews, review_count, rating_distribution.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It only reads. It looks things up on barnesandnoble.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/get-product-reviews
