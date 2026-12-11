# Get Galaxus Germany product reviews

Automatically get Galaxus Germany product reviews on galaxus.de. Read the written reviews of one Galaxus Germany (galaxus.de) product, by product number or link, from its reviews page: each review's id, title, text, stars, date, author name, verified purchase, helpful and unhelpful votes, pros and cons, pictures, the language it was written in, and the product version it is about (Galaxus shows the reviews of every version of a product together). Sort by most helpful (default) or newest, keep only one star rating, and read up to 50 at a time: pass next_cursor back as cursor for the next ones. Also returns the number of written reviews and of ratings. Texts are in German (Galaxus translates reviews written in another language).

- Site: galaxus.de
- Address: `reduck/galaxus.de/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.de/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.de/get-product-reviews
```

## Input

- `url` (string, optional): A galaxus.de product link. Give it or product_id.
- `sort` (string, optional): MOST_HELPFUL (the page's default) or NEWEST.
- `limit` (integer, optional): How many reviews to return.
- `stars` (integer, optional): Keep only the reviews with this many stars, as the page's star filter does. Omit for all.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first reviews.
- `product_id` (string, optional): The Galaxus product number, the number at the end of a product link (for example 13427633). Give it or url.

## Output

- `url` (string, required)
- `reviews` (array, required)
- `product_id` (string, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next reviews; null after the last one.
- `total_count` (integer, required): Number of written reviews that match the star filter.
- `name` (string | null, optional): Brand and name of the product, as the reviews page writes them.
- `rating_count` (integer | null, optional): Number of ratings of the product, with or without a text; null when the product has no review.

## FAQ

### What does "Get Galaxus Germany product reviews" do?

Read the written reviews of one Galaxus Germany (galaxus.de) product, by product number or link, from its reviews page: each review's id, title, text, stars, date, author name, verified purchase, helpful and unhelpful votes, pros and cons, pictures, the language it was written in, and the product version it is about (Galaxus shows the reviews of every version of a product together). Sort by most helpful (default) or newest, keep only one star rating, and read up to 50 at a time: pass next_cursor back as cursor for the next ones. Also returns the number of written reviews and of ratings. Texts are in German (Galaxus translates reviews written in another language).

### How do I automatically get Galaxus Germany product reviews on galaxus.de?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/get-product-reviews

### Is there a galaxus.de API to get Galaxus Germany product reviews?

You do not need one. "Get Galaxus Germany product reviews" drives the real galaxus.de pages in a browser, so it works whether or not galaxus.de offers an API for this.

### What information do I need to provide?

Optional: url, sort, limit, stars, cursor, product_id.

### What does it return?

It returns url, name, reviews, product_id, next_cursor, total_count, rating_count.

### Do I need to be logged in to galaxus.de?

No. It only uses pages of galaxus.de that are reachable without signing in.

### Does it change anything on galaxus.de, or only read data?

It only reads. It looks things up on galaxus.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.de/get-product-reviews
