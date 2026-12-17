# Get Swappa product reviews

Automatically get Swappa product reviews on swappa.com. Read the buyer reviews of one Swappa product, 20 a page, newest first, from its id (from search-products) or its product URL. Returns the average rating and review count the page states, and for each review its rating out of 5, text, author and date. Pass page for the next page; has_next_page is false on the last one, and a page past the last one is refused. A product with no review returns an empty list; an unknown product is refused.

- Site: swappa.com
- Address: `reduck/swappa.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/swappa.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/swappa.com/get-product-reviews
```

## Input

- `id` (string, optional): Product slug from search-products, for example apple-iphone-15.
- `url` (string, optional): The product page, https://swappa.com/listings/<product>, used when id is not given.
- `page` (integer, optional): Page of reviews (20 a page, newest first). has_next_page says when to stop.

## Output

- `id` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `rating` (number | null, optional): Average rating out of 5, as the page states it.
- `total_pages` (integer, optional)
- `review_count` (integer | null, optional): The review count the page states. It can differ from the number of reviews the pages list.

## FAQ

### What does "Get Swappa product reviews" do?

Read the buyer reviews of one Swappa product, 20 a page, newest first, from its id (from search-products) or its product URL. Returns the average rating and review count the page states, and for each review its rating out of 5, text, author and date. Pass page for the next page; has_next_page is false on the last one, and a page past the last one is refused. A product with no review returns an empty list; an unknown product is refused.

### How do I automatically get Swappa product reviews on swappa.com?

Ask an AI agent connected to Reduck to run reduck/swappa.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/swappa.com/get-product-reviews

### Is there a swappa.com API to get Swappa product reviews?

You do not need one. "Get Swappa product reviews" drives the real swappa.com pages in a browser, so it works whether or not swappa.com offers an API for this.

### What information do I need to provide?

Optional: id, url, page.

### What does it return?

It returns id, url, page, title, rating, reviews, total_pages, review_count, has_next_page.

### Do I need to be logged in to swappa.com?

No. It only uses pages of swappa.com that are reachable without signing in.

### Does it change anything on swappa.com, or only read data?

It only reads. It looks things up on swappa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/swappa.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/swappa.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/swappa.com/get-product-reviews
