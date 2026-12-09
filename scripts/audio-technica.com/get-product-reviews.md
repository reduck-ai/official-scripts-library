# Get Audio-Technica product reviews

Automatically get Audio-Technica product reviews on audio-technica.com. Read the customer reviews of one product of the Audio-Technica US store (audio-technica.com/en-us), one page of 10 at a time, in one of the sort orders of the product page (most recent, most helpful, lowest or highest rated, oldest, with images first). Takes the product page URL or its URL key (for example ath-m50x). Returns the reviews (rating, headline, text, author nickname, location, date, verified buyer, helpful votes), the rating summary (average, count, histogram, percent who recommend), the total and the number of pages. A product with no review returns an empty list. A URL that is not a product of the store is refused.

- Site: audio-technica.com
- Address: `reduck/audio-technica.com/get-product-reviews`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audio-technica.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/get-product-reviews
```

## Input

- `url` (string, required): The product page URL (https://www.audio-technica.com/en-us/ath-m50x), as search-products and get-product return it, or its URL key (ath-m50x).
- `page` (integer, optional): Page of 10 reviews. pages_total says how many there are.
- `sort` (string, optional): Newest (Most Recent, the page's default), MostHelpful, LowestRating, HighestRating, Oldest, MediaSort (reviews with images first).

## Output

- `url` (string, required)
- `page` (integer, required)
- `sort` (string, required)
- `reviews` (array, required)
- `pages_total` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sku` (string | null, optional): The SKU the reviews are kept under (the parent SKU for a product with options).
- `rating` (number | null, optional): Average stars out of 5. Null when nobody rated it.
- `review_count` (integer | null, optional)
- `rating_histogram` (object | null, optional): Number of ratings per star, for example {"5": 39}.
- `recommended_percent` (number | null, optional)

## FAQ

### What does "Get Audio-Technica product reviews" do?

Read the customer reviews of one product of the Audio-Technica US store (audio-technica.com/en-us), one page of 10 at a time, in one of the sort orders of the product page (most recent, most helpful, lowest or highest rated, oldest, with images first). Takes the product page URL or its URL key (for example ath-m50x). Returns the reviews (rating, headline, text, author nickname, location, date, verified buyer, helpful votes), the rating summary (average, count, histogram, percent who recommend), the total and the number of pages. A product with no review returns an empty list. A URL that is not a product of the store is refused.

### How do I automatically get Audio-Technica product reviews on audio-technica.com?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/get-product-reviews

### Is there a audio-technica.com API to get Audio-Technica product reviews?

You do not need one. "Get Audio-Technica product reviews" drives the real audio-technica.com pages in a browser, so it works whether or not audio-technica.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: page, sort.

### What does it return?

It returns sku, url, page, sort, rating, reviews, pages_total, review_count, has_next_page, total_results, rating_histogram, recommended_percent.

### Do I need to be logged in to audio-technica.com?

No. It only uses pages of audio-technica.com that are reachable without signing in.

### Does it change anything on audio-technica.com, or only read data?

It only reads. It looks things up on audio-technica.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audio-technica.com/get-product-reviews
