# Get Panasonic product reviews

Automatically get Panasonic product reviews on panasonic.com. Read the customer reviews of one product of the Panasonic US store (shop.panasonic.com) from its URL or handle (from get-product, search-products or list_deals), 30 at a time as the reviews panel of the page loads them: each review's id, star rating, title, text, pros, cons, nickname, location, date, whether the reviewer recommends it, helpful and not helpful votes, badges, photos, syndication source and Panasonic's replies. Choose the sort (relevance, the panel default, most recent, highest or lowest rating, most helpful) and filter by a star value; total_results is the number of reviews for that filter and has_next_page says when to stop. A product with no review returns an empty list.

- Site: panasonic.com
- Address: `reduck/panasonic.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/panasonic.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/panasonic.com/get-product-reviews
```

## Input

- `url` (string, optional): The product page, for example https://shop.panasonic.com/products/arc5-palm-shaver. Give url or handle.
- `page` (integer, optional): Page of 30 reviews, from 1.
- `sort` (string, optional): relevance (the panel default), most_recent, rating_desc, rating_asc or most_helpful.
- `handle` (string, optional): The product's handle, the last part of its URL. Give url or handle.
- `rating` (integer, optional): Keep only the reviews with this many stars. Omit for all.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required): The reviews id of the product, the store's product id.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of reviews for the filter.

## FAQ

### What does "Get Panasonic product reviews" do?

Read the customer reviews of one product of the Panasonic US store (shop.panasonic.com) from its URL or handle (from get-product, search-products or list_deals), 30 at a time as the reviews panel of the page loads them: each review's id, star rating, title, text, pros, cons, nickname, location, date, whether the reviewer recommends it, helpful and not helpful votes, badges, photos, syndication source and Panasonic's replies. Choose the sort (relevance, the panel default, most recent, highest or lowest rating, most helpful) and filter by a star value; total_results is the number of reviews for that filter and has_next_page says when to stop. A product with no review returns an empty list.

### How do I automatically get Panasonic product reviews on panasonic.com?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/get-product-reviews

### Is there a panasonic.com API to get Panasonic product reviews?

You do not need one. "Get Panasonic product reviews" drives the real panasonic.com pages in a browser, so it works whether or not panasonic.com offers an API for this.

### What information do I need to provide?

Optional: url, page, sort, handle, rating.

### What does it return?

It returns url, page, reviews, product_id, has_next_page, total_results.

### Do I need to be logged in to panasonic.com?

No. It only uses pages of panasonic.com that are reachable without signing in.

### Does it change anything on panasonic.com, or only read data?

It only reads. It looks things up on panasonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/panasonic.com/get-product-reviews
