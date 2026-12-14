# Get Roku product reviews

Automatically get Roku product reviews on roku.com. Read the customer reviews of one Roku US store product from its page URL (for example https://www.roku.com/products/players/roku-streaming-stick), one page of 8 at a time as the reviews panel of the page shows them: each review's id, star rating, title, text, nickname, location, date, whether the reviewer recommends it, helpful votes, badges, photos, syndication source and Roku's replies. Choose the sort the panel offers and filter by a star value; total_results is the number of reviews for that filter and has_next_page says when to stop. The reviews panel loads only for US visitors, so run it on a managed browser with a proxy in the US (browser: "cloud", country: "US").

- Site: roku.com
- Address: `reduck/roku.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/roku.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/roku.com/get-product-reviews
```

## Input

- `url` (string, required): The product page on www.roku.com, for example https://www.roku.com/products/players/roku-streaming-stick (the url of get-product or list_deals).
- `page` (integer, optional): Page of 8 reviews, from 1.
- `sort` (string, optional): rating_desc (Highest to Lowest Rating, the panel default), rating_asc, most_recent, most_helpful.
- `rating` (integer, optional): Keep only the reviews with this many stars, as a row of the panel's rating snapshot does. Omit for all.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required): The reviews id of the product, as the site gives it (for example roku_streaming_stick_3840R).
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Get Roku product reviews" do?

Read the customer reviews of one Roku US store product from its page URL (for example https://www.roku.com/products/players/roku-streaming-stick), one page of 8 at a time as the reviews panel of the page shows them: each review's id, star rating, title, text, nickname, location, date, whether the reviewer recommends it, helpful votes, badges, photos, syndication source and Roku's replies. Choose the sort the panel offers and filter by a star value; total_results is the number of reviews for that filter and has_next_page says when to stop. The reviews panel loads only for US visitors, so run it on a managed browser with a proxy in the US (browser: "cloud", country: "US").

### How do I automatically get Roku product reviews on roku.com?

Ask an AI agent connected to Reduck to run reduck/roku.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/get-product-reviews

### Is there a roku.com API to get Roku product reviews?

You do not need one. "Get Roku product reviews" drives the real roku.com pages in a browser, so it works whether or not roku.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: page, sort, rating.

### What does it return?

It returns url, page, reviews, product_id, has_next_page, total_results.

### Do I need to be logged in to roku.com?

No. It only uses pages of roku.com that are reachable without signing in.

### Does it change anything on roku.com, or only read data?

It only reads. It looks things up on roku.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/roku.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/roku.com/get-product-reviews
