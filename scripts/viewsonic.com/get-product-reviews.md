# Get ViewSonic US product reviews

Automatically get ViewSonic US product reviews on viewsonic.com. Read the customer reviews of one product of the ViewSonic US store (viewsonic.com/us), one page of the store's reviews panel at a time (5 a page, in the store's default order), from the product URL or its product id (the product_id that search-products and get-product return). Returns each review's rating, title, text, date, author's display name, verified-buyer flag, votes, pictures and the store's reply, with the average rating, the count per star, total, pages and has_next_page. A product with no review returns an empty list; a page past the last returns an empty list too.

- Site: viewsonic.com
- Address: `reduck/viewsonic.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/viewsonic.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/get-product-reviews
```

## Input

- `url` (string, optional): The product page on viewsonic.com/us. Pass url or product_id.
- `page` (integer, optional): The page of reviews, 5 a page. pages in the output says how many there are.
- `product_id` (string, optional): The store's product id, as search-products and get-product return it. Pass url or product_id.

## Output

- `page` (integer, required)
- `total` (integer, required): All the reviews of the product.
- `reviews` (array, required)
- `product_id` (string, required)
- `url` (string, optional)
- `pages` (integer, optional)
- `rating` (number | null, optional): Average stars out of 5, unrounded.
- `per_page` (integer, optional)
- `has_next_page` (boolean, optional)
- `rating_breakdown` (object | null, optional): Number of reviews per star, for example {"5_star": 4}.

## FAQ

### What does "Get ViewSonic US product reviews" do?

Read the customer reviews of one product of the ViewSonic US store (viewsonic.com/us), one page of the store's reviews panel at a time (5 a page, in the store's default order), from the product URL or its product id (the product_id that search-products and get-product return). Returns each review's rating, title, text, date, author's display name, verified-buyer flag, votes, pictures and the store's reply, with the average rating, the count per star, total, pages and has_next_page. A product with no review returns an empty list; a page past the last returns an empty list too.

### How do I automatically get ViewSonic US product reviews on viewsonic.com?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/get-product-reviews

### Is there a viewsonic.com API to get ViewSonic US product reviews?

You do not need one. "Get ViewSonic US product reviews" drives the real viewsonic.com pages in a browser, so it works whether or not viewsonic.com offers an API for this.

### What information do I need to provide?

Optional: url, page, product_id.

### What does it return?

It returns url, page, pages, total, rating, reviews, per_page, product_id, has_next_page, rating_breakdown.

### Do I need to be logged in to viewsonic.com?

No. It only uses pages of viewsonic.com that are reachable without signing in.

### Does it change anything on viewsonic.com, or only read data?

It only reads. It looks things up on viewsonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/viewsonic.com/get-product-reviews
