# Get Zalando product reviews

Automatically get Zalando product reviews on zalando.fr. Get the customer reviews of one product of the Zalando France store (zalando.fr), by its product id or its link. Returns the rating summary (average out of 5, number of ratings and how many of each star) and the written reviews: for each, its id, star rating, title, text and its language, a French translation when Zalando sends one, the date, the author's nickname, whether the site marks it as a verified purchase or as incentivized, and the site it comes from when it is not Zalando. Zalando shows the reviews of every color of the product and from all its country stores, so many are not in French. Sort by newest, oldest, highest or lowest rating, and keep only one star rating if you want. One call returns up to limit reviews (20 by default, as on the site; no maximum) and a nextCursor: pass it back with the same sort and rating to get the next ones, until nextCursor is null. A product can have star ratings with no written review. A product id that the store does not have fails with a message that says so.

- Site: zalando.fr
- Address: `reduck/zalando.fr/get-product-reviews`
- Updated: 2026-11-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zalando.fr/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product-reviews
```

## Input

- `product` (string, required): The Zalando product id (such as NI114D0HT-A11, from Search Zalando products) or a zalando.fr product link.
- `sort` (string, optional): The order of the reviews: newest (the site's default), oldest, highest_rating or lowest_rating.
- `limit` (integer, optional): The most reviews to return in this call. 20 is the site's own page. A limit above reviewCount returns them all.
- `cursor` (string, optional): The nextCursor of the previous call, to get the reviews after it. Use the same product, sort and rating as that call.
- `rating` (integer, optional): Keep only the reviews with this star rating, from 1 to 5. Omit it for all the reviews.

## Output

- `reviews` (array, required)
- `productId` (string, required)
- `nextCursor` (string | null, required): Pass it as cursor to get the next reviews. Null when there are no more.
- `ratingCount` (integer, required): How many customers rated the product, with or without a written review.
- `reviewCount` (integer, required): How many written reviews match the rating filter, across all the pages.
- `averageRating` (number | null, required): The average star rating, out of 5. Null when nobody rated the product.
- `ratingDistribution` (object, required): How many ratings each star count has, from "1" to "5".

## FAQ

### What does "Get Zalando product reviews" do?

Get the customer reviews of one product of the Zalando France store (zalando.fr), by its product id or its link. Returns the rating summary (average out of 5, number of ratings and how many of each star) and the written reviews: for each, its id, star rating, title, text and its language, a French translation when Zalando sends one, the date, the author's nickname, whether the site marks it as a verified purchase or as incentivized, and the site it comes from when it is not Zalando. Zalando shows the reviews of every color of the product and from all its country stores, so many are not in French. Sort by newest, oldest, highest or lowest rating, and keep only one star rating if you want. One call returns up to limit reviews (20 by default, as on the site; no maximum) and a nextCursor: pass it back with the same sort and rating to get the next ones, until nextCursor is null. A product can have star ratings with no written review. A product id that the store does not have fails with a message that says so.

### How do I automatically get Zalando product reviews on zalando.fr?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product-reviews

### Is there a zalando.fr API to get Zalando product reviews?

You do not need one. "Get Zalando product reviews" drives the real zalando.fr pages in a browser, so it works whether or not zalando.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: sort, limit, cursor, rating.

### What does it return?

It returns reviews, productId, nextCursor, ratingCount, reviewCount, averageRating, ratingDistribution.

### Do I need to be logged in to zalando.fr?

No. It only uses pages of zalando.fr that are reachable without signing in.

### Does it change anything on zalando.fr, or only read data?

It only reads. It looks things up on zalando.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zalando.fr/get-product-reviews
