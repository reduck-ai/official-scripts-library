# Get AT&T product reviews

Automatically get AT&T product reviews on att.com. Read the customer reviews of one AT&T product (accessories and the other products whose reviews the page shows in its Reviews panel), page by page as the panel loads them, newest first. Pass the product page URL as search-products, list_deals or get-product give it. Returns the SKU, the total number of reviews, the average rating, has_next_page and the reviews: id, rating, title, text, author nickname, date, recommended or not, helpful votes, secondary ratings (Design, Features...), badges (verified purchaser) and photos. A product whose page has no Reviews panel is refused.

- Site: att.com
- Address: `reduck/att.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/att.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/att.com/get-product-reviews
```

## Input

- `url` (string, required): The product page on www.att.com/buy/, as search-products, list_deals or get-product return it.
- `page` (integer, optional): Page of reviews, in the panel's page size. has_next_page says when to stop.

## Output

- `url` (string, required): The product page read.
- `page` (integer, required): The page returned.
- `sku_id` (string, required): SKU whose reviews these are.
- `reviews` (array, required): The reviews of the page, newest first.
- `page_size` (integer, required): Reviews per page, as the panel loads them.
- `has_next_page` (boolean, required): True when more reviews follow.
- `total_results` (integer | null, optional): Number of written reviews of the product.
- `average_rating` (number | null, optional): Average overall rating out of 5.

## FAQ

### What does "Get AT&T product reviews" do?

Read the customer reviews of one AT&T product (accessories and the other products whose reviews the page shows in its Reviews panel), page by page as the panel loads them, newest first. Pass the product page URL as search-products, list_deals or get-product give it. Returns the SKU, the total number of reviews, the average rating, has_next_page and the reviews: id, rating, title, text, author nickname, date, recommended or not, helpful votes, secondary ratings (Design, Features...), badges (verified purchaser) and photos. A product whose page has no Reviews panel is refused.

### How do I automatically get AT&T product reviews on att.com?

Ask an AI agent connected to Reduck to run reduck/att.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/get-product-reviews

### Is there a att.com API to get AT&T product reviews?

You do not need one. "Get AT&T product reviews" drives the real att.com pages in a browser, so it works whether or not att.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: page.

### What does it return?

It returns url, page, sku_id, reviews, page_size, has_next_page, total_results, average_rating.

### Do I need to be logged in to att.com?

No. It only uses pages of att.com that are reachable without signing in.

### Does it change anything on att.com, or only read data?

It only reads. It looks things up on att.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/att.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/att.com/get-product-reviews
