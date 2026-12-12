# Get Onkyo USA product reviews

Automatically get Onkyo USA product reviews on onkyousa.com. Read the reviews of one product of the Onkyo US store (onkyo.com, formerly onkyousa.com) from its page URL, as list_deals and get-product return it, one page at a time: each review's id, rating, title, text, nickname, date, recommendation, incentivized flag, helpful votes and photos, with the total number of reviews. Optional: offset, limit (up to 100) and a sort (relevancy as the page shows them, newest, oldest, highest_rating, lowest_rating). Pass next_offset back as offset for the next page; it is null on the last one. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

- Site: onkyousa.com
- Address: `reduck/onkyousa.com/get-product-reviews`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/onkyousa.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/get-product-reviews
```

## Input

- `url` (string, required): The product page on onkyo.com, as list_deals returns it (for example https://onkyo.com/home-audio/gx-30arc).
- `sort` (string, optional): The order of the reviews. relevancy is the page's own order.
- `limit` (integer, optional): The most reviews to return.
- `offset` (integer, optional): next_offset of the previous page; 0 for the first.

## Output

- `url` (string, required): The product page read.
- `name` (string, required): The model name of the page.
- `total` (integer, required): The number of reviews with text the product has.
- `reviews` (array, required)
- `product_id` (string, required): Bazaarvoice's id of the product.
- `next_offset` (integer | null, required): Pass as offset for the next page. Null on the last page.
- `sort` (string, optional): The order used.
- `offset` (integer, optional): The offset of the first review returned.

## FAQ

### What does "Get Onkyo USA product reviews" do?

Read the reviews of one product of the Onkyo US store (onkyo.com, formerly onkyousa.com) from its page URL, as list_deals and get-product return it, one page at a time: each review's id, rating, title, text, nickname, date, recommendation, incentivized flag, helpful votes and photos, with the total number of reviews. Optional: offset, limit (up to 100) and a sort (relevancy as the page shows them, newest, oldest, highest_rating, lowest_rating). Pass next_offset back as offset for the next page; it is null on the last one. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

### How do I automatically get Onkyo USA product reviews on onkyousa.com?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/get-product-reviews

### Is there a onkyousa.com API to get Onkyo USA product reviews?

You do not need one. "Get Onkyo USA product reviews" drives the real onkyousa.com pages in a browser, so it works whether or not onkyousa.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: sort, limit, offset.

### What does it return?

It returns url, name, sort, total, offset, reviews, product_id, next_offset.

### Do I need to be logged in to onkyousa.com?

No. It only uses pages of onkyousa.com that are reachable without signing in.

### Does it change anything on onkyousa.com, or only read data?

It only reads. It looks things up on onkyousa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/onkyousa.com/get-product-reviews
