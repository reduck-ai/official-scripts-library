# Get Back Market US product reviews

Automatically get Back Market US product reviews on backmarket.com. Lists the customer reviews of one Back Market US product (backmarket.com/en-us), from its URL or id, 10 at a time in the order of the site: rating, comment, date, country, language, first name of the author, the product bought and its purchase date, helpful votes and the ratings by topic (battery, camera, shipping...). Pass next_cursor back as cursor for the next page; it is null after the last page. The reviews cover all variants of the product model.

- Site: backmarket.com
- Address: `reduck/backmarket.com/get-product-reviews`
- Updated: 2026-12-10 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product-reviews
```

## Input

- `id` (string, optional): The product id (UUID), as search-products and get-product return it.
- `url` (string, optional): A Back Market US product page. Give url or id.
- `cursor` (string, optional): next_cursor of the previous call; omit for the first page.

## Output

- `id` (string, required)
- `reviews` (array, required)
- `next_cursor` (string | null, required): Pass it back as cursor for the next page; null after the last page.

## FAQ

### What does "Get Back Market US product reviews" do?

Lists the customer reviews of one Back Market US product (backmarket.com/en-us), from its URL or id, 10 at a time in the order of the site: rating, comment, date, country, language, first name of the author, the product bought and its purchase date, helpful votes and the ratings by topic (battery, camera, shipping...). Pass next_cursor back as cursor for the next page; it is null after the last page. The reviews cover all variants of the product model.

### How do I automatically get Back Market US product reviews on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product-reviews

### Is there a backmarket.com API to get Back Market US product reviews?

You do not need one. "Get Back Market US product reviews" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Optional: id, url, cursor.

### What does it return?

It returns id, reviews, next_cursor.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It only reads. It looks things up on backmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/get-product-reviews
