# Get Academy product reviews

Automatically get Academy product reviews on academy.com. Read one page of the customer reviews of an Academy Sports + Outdoors product by its part number, 10 at a time, sorted newest first, most helpful, highest or lowest rated, or oldest, optionally only one star rating, only reviews with photos or only verified purchases. Each review gives its rating, title, text, author, date, recommendation, helpful votes, verified and incentivized badges, the site it was first posted on, photos and secondary ratings. total_results is the count for the filters. A part number with no review returns an empty list, and so does one the site does not know: its review service answers both the same way. Works on a managed browser without a proxy.

- Site: academy.com
- Address: `reduck/academy.com/get-product-reviews`
- Updated: 2026-11-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/academy.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product-reviews
```

## Input

- `part_number` (string, required): The product's part number, as Search Academy products and Get Academy product return it (for example 111805768).
- `page` (integer, optional): Review page, from 1, 10 reviews each.
- `sort` (any, optional)
- `rating` (integer | null, optional): Only reviews with this many stars.
- `with_media` (boolean, optional): Only reviews with photos or videos.
- `verified_only` (boolean, optional): Only reviews from verified purchases.

## Output

- `page` (integer, required)
- `reviews` (array, required)
- `part_number` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Get Academy product reviews" do?

Read one page of the customer reviews of an Academy Sports + Outdoors product by its part number, 10 at a time, sorted newest first, most helpful, highest or lowest rated, or oldest, optionally only one star rating, only reviews with photos or only verified purchases. Each review gives its rating, title, text, author, date, recommendation, helpful votes, verified and incentivized badges, the site it was first posted on, photos and secondary ratings. total_results is the count for the filters. A part number with no review returns an empty list, and so does one the site does not know: its review service answers both the same way. Works on a managed browser without a proxy.

### How do I automatically get Academy product reviews on academy.com?

Ask an AI agent connected to Reduck to run reduck/academy.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product-reviews

### Is there a academy.com API to get Academy product reviews?

You do not need one. "Get Academy product reviews" drives the real academy.com pages in a browser, so it works whether or not academy.com offers an API for this.

### What information do I need to provide?

Required: part_number. Optional: page, sort, rating, with_media, verified_only.

### What does it return?

It returns page, reviews, part_number, has_next_page, total_results.

### Do I need to be logged in to academy.com?

No. It only uses pages of academy.com that are reachable without signing in.

### Does it change anything on academy.com, or only read data?

It only reads. It looks things up on academy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/academy.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/academy.com/get-product-reviews
