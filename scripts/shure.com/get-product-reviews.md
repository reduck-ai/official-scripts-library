# Get Shure USA product reviews

Automatically get Shure USA product reviews on shure.com. Read the reviews of one product of the Shure US site (shure.com/en-US) from its page URL, one page at a time, in the order the caller picks: each review's id, rating, headline, text, nickname, location, date, recommendation, verified buyer flag, disclosure, helpful votes, the tags of the review and its photos, with the total number of reviews. Pass next_offset back as offset for the next page; it is null on the last one.

- Site: shure.com
- Address: `reduck/shure.com/get-product-reviews`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shure.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shure.com/get-product-reviews
```

## Input

- `url` (string, required): The product page on shure.com/en-US, as search-products and list_deals return it (for example https://www.shure.com/en-US/products/microphones/sm58).
- `sort` (string, required): The order of the reviews, one of the sorts of the page.
- `limit` (integer, required): The most reviews to return, up to 25.
- `offset` (integer, required): next_offset of the previous page; 0 for the first.

## Output

- `url` (string, required): The product page read.
- `total` (integer, required): The number of reviews the product has.
- `reviews` (array, required): The reviews of the page asked, in the order asked.
- `product_id` (string, required): PowerReviews' id of the product (the last part of its URL).
- `next_offset` (integer | null, required): Pass as offset for the next page. Null on the last page.
- `sort` (string, optional): The order used.
- `offset` (integer, optional): The offset of the first review returned.

## FAQ

### What does "Get Shure USA product reviews" do?

Read the reviews of one product of the Shure US site (shure.com/en-US) from its page URL, one page at a time, in the order the caller picks: each review's id, rating, headline, text, nickname, location, date, recommendation, verified buyer flag, disclosure, helpful votes, the tags of the review and its photos, with the total number of reviews. Pass next_offset back as offset for the next page; it is null on the last one.

### How do I automatically get Shure USA product reviews on shure.com?

Ask an AI agent connected to Reduck to run reduck/shure.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/get-product-reviews

### Is there a shure.com API to get Shure USA product reviews?

You do not need one. "Get Shure USA product reviews" drives the real shure.com pages in a browser, so it works whether or not shure.com offers an API for this.

### What information do I need to provide?

Required: url, sort, offset, limit.

### What does it return?

It returns url, sort, total, offset, reviews, product_id, next_offset.

### Do I need to be logged in to shure.com?

No. It only uses pages of shure.com that are reachable without signing in.

### Does it change anything on shure.com, or only read data?

It only reads. It looks things up on shure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shure.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shure.com/get-product-reviews
