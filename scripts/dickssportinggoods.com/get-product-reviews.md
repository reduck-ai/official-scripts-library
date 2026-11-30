# Get DICK'S product reviews

Automatically get DICK'S product reviews on dickssportinggoods.com. Read one page of the customer reviews of a DICK'S Sporting Goods product, 15 at a time as the site loads them, with the site's sort orders and its filters (star rating, with images or videos, verified purchases). Each review gives its rating, title, text, author, date, recommendation, helpful votes, verified and incentivized badges, the site it was first posted on, photos and the secondary ratings (quality, value, fit). total_results is the count for the filters. A product with no review returns an empty list, and so does a product id the site does not know: the site answers both the same way.

- Site: dickssportinggoods.com
- Address: `reduck/dickssportinggoods.com/get-product-reviews`
- Updated: 2026-11-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dickssportinggoods.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product-reviews
```

## Input

- `product` (string, required): The product id, as Search DICK'S products and Get DICK'S product return it (for example 17YETARMBLR30WMGSODR).
- `page` (integer, optional): Review page, from 1, 15 reviews each. has_next_page says when to stop.
- `sort` (any, optional): The site's sort orders for reviews.
- `rating` (integer | null, optional): Only reviews with this many stars.
- `with_media` (boolean, optional): Only reviews with images or videos.
- `verified_only` (boolean, optional): Only reviews from verified purchases.

## Output

- `page` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The count of reviews for the filters.

## FAQ

### What does "Get DICK'S product reviews" do?

Read one page of the customer reviews of a DICK'S Sporting Goods product, 15 at a time as the site loads them, with the site's sort orders and its filters (star rating, with images or videos, verified purchases). Each review gives its rating, title, text, author, date, recommendation, helpful votes, verified and incentivized badges, the site it was first posted on, photos and the secondary ratings (quality, value, fit). total_results is the count for the filters. A product with no review returns an empty list, and so does a product id the site does not know: the site answers both the same way.

### How do I automatically get DICK'S product reviews on dickssportinggoods.com?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product-reviews

### Is there a dickssportinggoods.com API to get DICK'S product reviews?

You do not need one. "Get DICK'S product reviews" drives the real dickssportinggoods.com pages in a browser, so it works whether or not dickssportinggoods.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page, sort, rating, with_media, verified_only.

### What does it return?

It returns page, reviews, product_id, has_next_page, total_results.

### Do I need to be logged in to dickssportinggoods.com?

No. It only uses pages of dickssportinggoods.com that are reachable without signing in.

### Does it change anything on dickssportinggoods.com, or only read data?

It only reads. It looks things up on dickssportinggoods.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dickssportinggoods.com/get-product-reviews
