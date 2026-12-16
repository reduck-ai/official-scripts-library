# Get the reviews of a Sony Store Germany product

Automatically get the reviews of a Sony Store Germany product on sony.de. Reads the customer reviews of one product of www.sony.de, one page per call, as the reviews section of its product page loads them from Bazaarvoice: with the sort orders of that section (most relevant, most helpful, highest or lowest rating, newest) and an optional star filter. Each review has its stars, title, text, reviewer, date, language, recommendation, badges, helpful votes, secondary ratings and photos. Also returns the average rating, the review count and the count of each star value of the product's model. Reviews belong to the model (all its colours), in all the European languages the page shows. next_cursor gives the next page.

- Site: sony.de
- Address: `reduck/sony.de/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sony.de/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sony.de/get-product-reviews
```

## Input

- `product` (string, required): A Sony Store product code (wh1000xm5b.ce7, the id of search-products), or the link of a product of www.sony.de: a store link (/store/product/...), a permalink, or a product page (/electronics/...?sku=...).
- `sort` (string, optional): The order of the reviews section: relevant (Relevanteste), helpful (Hilfreichste), highest (Beurteilungen absteigend, the page's default), lowest (Beurteilungen aufsteigend), recent (Neueste).
- `limit` (integer, optional): How many reviews to return. The page shows 8.
- `cursor` (string, optional): Where the page starts: "0" for the first, else the next_cursor of the previous call.
- `rating` (integer, optional): Only the reviews with this number of stars. Omit for all.

## Output

- `url` (string, required)
- `reviews` (array, required)
- `product_id` (string | null, required): The model id Bazaarvoice files the reviews under, e.g. wh-1000xm5.
- `next_cursor` (string | null, required): The cursor of the next page; null on the last page.
- `review_count` (integer | null, required): All the reviews and ratings of the model.
- `total_results` (integer, required): The reviews that match the star filter, across all pages.
- `average_rating` (number | null, required): Out of 5.
- `rating_breakdown` (object | null, required): The number of ratings of each star value, e.g. {"5_star": 1800}.

## FAQ

### What does "Get the reviews of a Sony Store Germany product" do?

Reads the customer reviews of one product of www.sony.de, one page per call, as the reviews section of its product page loads them from Bazaarvoice: with the sort orders of that section (most relevant, most helpful, highest or lowest rating, newest) and an optional star filter. Each review has its stars, title, text, reviewer, date, language, recommendation, badges, helpful votes, secondary ratings and photos. Also returns the average rating, the review count and the count of each star value of the product's model. Reviews belong to the model (all its colours), in all the European languages the page shows. next_cursor gives the next page.

### How do I automatically get the reviews of a Sony Store Germany product on sony.de?

Ask an AI agent connected to Reduck to run reduck/sony.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/get-product-reviews

### Is there a sony.de API to get the reviews of a Sony Store Germany product?

You do not need one. "Get the reviews of a Sony Store Germany product" drives the real sony.de pages in a browser, so it works whether or not sony.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: sort, limit, cursor, rating.

### What does it return?

It returns url, reviews, product_id, next_cursor, review_count, total_results, average_rating, rating_breakdown.

### Do I need to be logged in to sony.de?

No. It only uses pages of sony.de that are reachable without signing in.

### Does it change anything on sony.de, or only read data?

It only reads. It looks things up on sony.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sony.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sony.de/get-product-reviews
