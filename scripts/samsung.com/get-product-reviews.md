# Get Samsung product reviews

Automatically get Samsung product reviews on samsung.com. Read the customer reviews of a Samsung product in the US, French or German store, one page at a time.

- Site: samsung.com
- Address: `reduck/samsung.com/get-product-reviews`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Give it the product's model code or link, and choose the order or a star rating to filter on. You get the product's rating and review count and, for each review, the author, rating, full text, date, photos and Samsung's response. A page holds 8 reviews in the US store and 100 in the French and German ones. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/samsung.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-product-reviews
```

## Input

- `url` (string, optional): Samsung product link that ends with the model code. Used when no product_id is given; it is read in the store it belongs to.
- `page` (integer, optional): Page of reviews, starting at 1.
- `sort` (string, optional): Order of the reviews, as the store offers it: most relevant, most helpful, highest rating first, lowest rating first, featured, most recent.
- `rating` (integer, optional): Only the reviews with this star rating. Omit for all.
- `country` (string, optional): The Samsung store to read a product_id in: us, fr or de. A url is read in its own store.
- `product_id` (string, optional): Samsung model code (SKU), for example SM-R640NZKAXEF, as productId of Search Samsung products.

## Output

- `page` (integer, required)
- `country` (string, required)
- `hasMore` (boolean, required): True when a next page exists.
- `reviews` (array, required): The reviews of this page, in the order asked. Empty for a product with no review and for a page after the last one.
- `pageSize` (integer, required): Reviews per page in this store.
- `productId` (string, required): Model code (SKU) of the product.
- `url` (string | null, optional)
- `name` (string | null, optional)
- `sort` (string, optional)
- `total` (integer | null, optional): Number of reviews that match the rating filter.
- `rating` (number | null, optional): The product's average rating out of 5.
- `reviewCount` (integer | null, optional): The product's number of reviews, all ratings.
- `ratingFilter` (integer | null, optional)

## FAQ

### What does "Get Samsung product reviews" do?

Read the customer reviews of a product of the Samsung store of the US, France or Germany, by its model code or link, one page at a time, in any of the store's orders (relevance, most helpful, highest or lowest rating, featured, most recent) and optionally only those with one star rating. A page holds 8 reviews in the US store and 100 in the French and German ones, as each store's product page loads them. Returns the product's rating and review count, the number of reviews that match, whether a next page exists and, for each review, its id, author, location, rating, title (US store only), full text, date, whether the author recommends the product, helpful votes, whether it was written in exchange for an incentive, the Samsung site it was first published on when it comes from another country, sub-ratings (quality, design...), tags, photos and Samsung's response. A product with no review, and a page after the last one, return an empty list.

### How do I automatically get Samsung product reviews on samsung.com?

Ask an AI agent connected to Reduck to run reduck/samsung.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-product-reviews

### Is there a samsung.com API to get Samsung product reviews?

You do not need one. "Get Samsung product reviews" drives the real samsung.com pages in a browser, so it works whether or not samsung.com offers an API for this.

### What information do I need to provide?

Optional: url, page, sort, rating, country, product_id.

### What does it return?

It returns url, name, page, sort, total, rating, country, hasMore, reviews, pageSize, productId, reviewCount, ratingFilter.

### Do I need to be logged in to samsung.com?

No. It only uses pages of samsung.com that are reachable without signing in.

### Does it change anything on samsung.com, or only read data?

It only reads. It looks things up on samsung.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/samsung.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/samsung.com/get-product-reviews
