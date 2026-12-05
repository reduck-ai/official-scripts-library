# Get Dyson product reviews (Germany)

Automatically get Dyson product reviews (Germany) on dyson.de. Read the customer reviews of a product in the Dyson Germany store, with ratings, text and Dyson's responses.

- Site: dyson.de
- Address: `reduck/dyson.de/get-product-reviews`
- Updated: 2026-12-02 (v3)
- Author: Reduck AI (reduck)

## About

Use it to see what buyers say about a product. It reads 8 reviews at a time, German reviews first or sorted as you choose, and can keep only reviews with one star rating. Each review has its author, language, rating, title, full text, date, votes, photos and Dyson's response. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dyson.de/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dyson.de/get-product-reviews
```

## Input

- `product` (string, required): Dyson product code, for example 494724-01 (id of Search Dyson products), or a product link of this store.
- `page` (integer, optional): Page of reviews, starting at 1, 8 reviews a page.
- `sort` (string, optional): Order of the reviews: the product page's own (reviews in the store's language first), most recent, most helpful, highest rating first, lowest rating first.
- `rating` (integer, optional): Only the reviews with this star rating. Omit for all.

## Output

- `page` (integer, required)
- `country` (string, required)
- `reviews` (array, required): The reviews of this page, in the order asked. Empty for a product with no review and for a page after the last one.
- `page_size` (integer, required)
- `product_id` (string, required)
- `has_next_page` (boolean, required)
- `name` (string | null, optional)
- `sort` (string, optional)
- `total` (integer | null, optional): Number of reviews that match the rating filter.
- `rating` (number | null, optional): The product's average rating out of 5.
- `review_count` (integer | null, optional): The product's number of reviews, all ratings.
- `rating_filter` (integer | null, optional)

## FAQ

### What does "Get Dyson product reviews (Germany)" do?

Read the customer reviews of a product of the Dyson Germany store (dyson.de), by its product code or link, 8 at a time as the product page shows them, in the page's order (reviews in German first) or by most recent, most helpful, highest or lowest rating, and optionally only those with one star rating. Returns the product's rating and review count, the number of reviews that match, whether a next page exists and, for each review, its id, author, location, language, rating, title, full text, date, whether the author recommends the product, helpful and unhelpful votes, whether it was written in exchange for an incentive, whether it comes from another site, sub-ratings, photos and Dyson's response. The store shows reviews written in several European languages. A product with no review, and a page after the last one, return an empty list.

### How do I automatically get Dyson product reviews (Germany) on dyson.de?

Ask an AI agent connected to Reduck to run reduck/dyson.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.de/get-product-reviews

### Is there a dyson.de API to get Dyson product reviews (Germany)?

You do not need one. "Get Dyson product reviews (Germany)" drives the real dyson.de pages in a browser, so it works whether or not dyson.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: page, sort, rating.

### What does it return?

It returns name, page, sort, total, rating, country, reviews, page_size, product_id, review_count, has_next_page, rating_filter.

### Do I need to be logged in to dyson.de?

No. It only uses pages of dyson.de that are reachable without signing in.

### Does it change anything on dyson.de, or only read data?

It only reads. It looks things up on dyson.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dyson.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.de/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dyson.de/get-product-reviews
