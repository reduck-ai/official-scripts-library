# Get refurbed.de product reviews

Automatically get refurbed.de product reviews on refurbed.de. Read the reviews of one product of refurbed.de, the German shop of refurbished tech, from its URL (as get-product and search-products return it). The reviews are those of the product's Trustpilot reviews panel ("Dieses Gerät"): they cover every version of the product (storage, colour, condition) and are the reviews written in German. Returns 10 reviews at a time, newest first, each with its id, text, stars, date, date of experience, author name, the ratings it gives per aspect (for example battery life, value for money) and its pictures; pass next_cursor back as cursor for the next 10, and stars to keep one star rating only. The first page also returns the product's average rating, its number of reviews per star rating and its average per aspect, as Trustpilot counts them in every language. A product with no review yet returns no reviews and a count of 0. A URL that is not a refurbed.de product page is refused. Texts are in German.

- Site: refurbed.de
- Address: `reduck/refurbed.de/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/refurbed.de/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/refurbed.de/get-product-reviews
```

## Input

- `url` (string, required): URL of a refurbed.de product page, e.g. https://www.refurbed.de/p/iphone-15/98158/ (the offer part ?offer=... can stay).
- `stars` (integer, optional): Keep only the reviews with this number of stars, as the panel's star filter does.
- `cursor` (string, optional): next_cursor of the previous call, to read the next 10 reviews. Omit it for the first ones.

## Output

- `url` (string, required): The product page the reviews were read on.
- `reviews` (array, required): Up to 10 reviews, newest first.
- `product_id` (string, required): The product id of the URL (the number in its path).
- `next_cursor` (string | null, required): Pass it back as cursor for the next 10 reviews; null when there are no more.
- `rating` (number | null, optional): The product's average stars on Trustpilot, out of 5. First page only (no cursor), else null.
- `star_counts` (object | null, optional): Number of reviews with 1 to 5 stars, in every language. First page only, else null.
- `review_count` (integer | null, optional): The product's number of reviews on Trustpilot, in every language. First page only, else null.
- `aspect_ratings` (array | null, optional): The product's average rating per aspect (battery life, value for money, quality, condition), out of 5. First page only, else null.

## FAQ

### What does "Get refurbed.de product reviews" do?

Read the reviews of one product of refurbed.de, the German shop of refurbished tech, from its URL (as get-product and search-products return it). The reviews are those of the product's Trustpilot reviews panel ("Dieses Gerät"): they cover every version of the product (storage, colour, condition) and are the reviews written in German. Returns 10 reviews at a time, newest first, each with its id, text, stars, date, date of experience, author name, the ratings it gives per aspect (for example battery life, value for money) and its pictures; pass next_cursor back as cursor for the next 10, and stars to keep one star rating only. The first page also returns the product's average rating, its number of reviews per star rating and its average per aspect, as Trustpilot counts them in every language. A product with no review yet returns no reviews and a count of 0. A URL that is not a refurbed.de product page is refused. Texts are in German.

### How do I automatically get refurbed.de product reviews on refurbed.de?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/get-product-reviews

### Is there a refurbed.de API to get refurbed.de product reviews?

You do not need one. "Get refurbed.de product reviews" drives the real refurbed.de pages in a browser, so it works whether or not refurbed.de offers an API for this.

### What information do I need to provide?

Required: url. Optional: stars, cursor.

### What does it return?

It returns url, rating, reviews, product_id, next_cursor, star_counts, review_count, aspect_ratings.

### Do I need to be logged in to refurbed.de?

No. It only uses pages of refurbed.de that are reachable without signing in.

### Does it change anything on refurbed.de, or only read data?

It only reads. It looks things up on refurbed.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/refurbed.de/get-product-reviews
