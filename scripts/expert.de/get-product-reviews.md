# Get expert.de product reviews

Automatically get expert.de product reviews on expert.de. Reads the written reviews of one expert.de product (the German electronics shop), from its URL or its webcode, one page at a time, with the sort orders and the star filter of the reviews section of its page. Returns the product's rating, rating count and breakdown, the number of reviews that match, and for each review its rating, title, text, author, date, recommendation, verified-purchase badge, the site it was syndicated from, helpful votes and photos, plus a cursor for the next page. A product nobody rated returns no reviews.

- Site: expert.de
- Address: `reduck/expert.de/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.de/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.de/get-product-reviews
```

## Input

- `url` (string, optional): The page of an expert.de product, as search-products, list_deals or get-product return it (…/<webcode>-<name>.html). Give url or webcode.
- `sort` (string, optional): The order of the reviews section's sort list: relevant (Relevanteste), helpful (Hilfreichste), highest (Beurteilungen absteigend), lowest (Beurteilungen aufsteigend), recent (Neueste).
- `limit` (integer, optional): How many reviews to return in one call. The section's "more reviews" button loads 30.
- `cursor` (string, optional): The next_cursor of a previous call with the same product, sort and rating, to read the next page. 0 for the first page.
- `rating` (integer, optional): Only the reviews with this many stars, as the star filter of the section. Omit for all.
- `webcode` (string, optional): The expert webcode of the product, for example 12940237730. Give url or webcode.

## Output

- `url` (string, required): The page of the product, as get-product returns it.
- `sort` (string, required): The sort of this page of reviews.
- `total` (integer, required): The number of written reviews that match the star filter, over all pages.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated the product.
- `reviews` (array, required): This page of reviews, in the sort asked.
- `webcode` (string, required)
- `requested` (string, required): The url or webcode passed in.
- `article_id` (string, required): The article id of the site (e_<n>).
- `next_cursor` (string | null, required): Pass it as cursor, with the same product, sort and rating, to read the next page. Null on the last page.
- `review_count` (integer | null, required): The number of ratings the average is made of, written or not.
- `rating_filter` (integer | null, required): The stars the reviews were filtered on; null for all.
- `rating_breakdown` (object | null, required): The number of ratings for each star value, for example {"5_star": 370}.

## FAQ

### What does "Get expert.de product reviews" do?

Reads the written reviews of one expert.de product (the German electronics shop), from its URL or its webcode, one page at a time, with the sort orders and the star filter of the reviews section of its page. Returns the product's rating, rating count and breakdown, the number of reviews that match, and for each review its rating, title, text, author, date, recommendation, verified-purchase badge, the site it was syndicated from, helpful votes and photos, plus a cursor for the next page. A product nobody rated returns no reviews.

### How do I automatically get expert.de product reviews on expert.de?

Ask an AI agent connected to Reduck to run reduck/expert.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/get-product-reviews

### Is there a expert.de API to get expert.de product reviews?

You do not need one. "Get expert.de product reviews" drives the real expert.de pages in a browser, so it works whether or not expert.de offers an API for this.

### What information do I need to provide?

Optional: url, sort, limit, cursor, rating, webcode.

### What does it return?

It returns url, sort, total, rating, reviews, webcode, requested, article_id, next_cursor, review_count, rating_filter, rating_breakdown.

### Do I need to be logged in to expert.de?

No. It only uses pages of expert.de that are reachable without signing in.

### Does it change anything on expert.de, or only read data?

It only reads. It looks things up on expert.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.de/get-product-reviews
