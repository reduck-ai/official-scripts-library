# Get Denon product reviews

Automatically get Denon product reviews on denon.com. Read the customer reviews of one product of the Denon US store (denon.com/en-us), from its URL or its product id (for example 300609), one page at a time, in the order the product page shows them (5 per page). Returns the product's rating, review count and star distribution, and each review's stars, title, text, author, date, verified-buyer badge and helpful votes, plus a cursor for the next page: pass it back to continue, until no cursor comes back. An archived product shows only its star rating, so its list of reviews is empty.

- Site: denon.com
- Address: `reduck/denon.com/get-product-reviews`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product-reviews
```

## Input

- `id` (string, optional): The Denon product id, as search-products and get-product return it, for example 300609 or 137284-refurbished. Give url or id.
- `url` (string, optional): The product page, as search-products and get-product return it (https://www.denon.com/en-us/product/...). Give url or id.
- `cursor` (string, optional): next_cursor from a previous call on the same product; returns the next page of reviews. Omit for the first page.

## Output

- `sku` (string, required): The variant the page shows, for example 300609-01-00-101.
- `url` (string, required): The product's page, in the form get-product takes.
- `reviews` (array, required)
- `next_cursor` (string | null, required): Pass it as cursor to read the next page. Null on the last page.
- `id` (string | null, optional)
- `page` (integer, optional): The page of reviews returned, from 1.
- `title` (string | null, optional)
- `rating` (number | null, optional): Average stars out of 5 (one decimal). Null when the page shows no list of reviews.
- `total_pages` (integer, optional)
- `review_count` (integer | null, optional)
- `rating_distribution` (object | null, optional): Number of reviews for each star count, keys 1 to 5.

## FAQ

### What does "Get Denon product reviews" do?

Read the customer reviews of one product of the Denon US store (denon.com/en-us), from its URL or its product id (for example 300609), one page at a time, in the order the product page shows them (5 per page). Returns the product's rating, review count and star distribution, and each review's stars, title, text, author, date, verified-buyer badge and helpful votes, plus a cursor for the next page: pass it back to continue, until no cursor comes back. An archived product shows only its star rating, so its list of reviews is empty.

### How do I automatically get Denon product reviews on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product-reviews

### Is there a denon.com API to get Denon product reviews?

You do not need one. "Get Denon product reviews" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Optional: id, url, cursor.

### What does it return?

It returns id, sku, url, page, title, rating, reviews, next_cursor, total_pages, review_count, rating_distribution.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It only reads. It looks things up on denon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/get-product-reviews
