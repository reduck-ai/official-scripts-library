# Get Razer US store product reviews

Automatically get Razer US store product reviews on razer.com. Get the customer reviews of one product of the Razer US store (razer.com), from its page URL or its part number, one page of 10 at a time as the store's View All Reviews panel shows them, in the store's sort order (newest, relevance, highest-rated, lowest-rated). Each review has its title, text, rating out of 5, author alias, date, source and photo and video links. Also returns the review count, the number of pages and the review filters with their counts (rating, model, colour, source). The store groups the reviews of a product family, so the colours of one product share their reviews. A product with no review returns an empty list.

- Site: razer.com
- Address: `reduck/razer.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/razer.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/razer.com/get-product-reviews
```

## Input

- `id` (string, optional): Razer part number (SKU), e.g. RZ01-05240100-R3U1. Give url or id.
- `url` (string, optional): A product page of www.razer.com (the url of a search-products item or of get-product). Give url or id.
- `page` (integer, optional): Page of reviews, 10 a page. has_next_page says when to stop.
- `sort` (string, optional): The store's sort order of the reviews (newest is the store's default).

## Output

- `url` (string, required)
- `page` (integer, required)
- `sort` (string, required)
- `filters` (array, required): The filters of the reviews panel with their counts, e.g. rating 5 (40).
- `reviews` (array, required)
- `product_id` (string, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `rating` (number | null, optional)

## FAQ

### What does "Get Razer US store product reviews" do?

Get the customer reviews of one product of the Razer US store (razer.com), from its page URL or its part number, one page of 10 at a time as the store's View All Reviews panel shows them, in the store's sort order (newest, relevance, highest-rated, lowest-rated). Each review has its title, text, rating out of 5, author alias, date, source and photo and video links. Also returns the review count, the number of pages and the review filters with their counts (rating, model, colour, source). The store groups the reviews of a product family, so the colours of one product share their reviews. A product with no review returns an empty list.

### How do I automatically get Razer US store product reviews on razer.com?

Ask an AI agent connected to Reduck to run reduck/razer.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/get-product-reviews

### Is there a razer.com API to get Razer US store product reviews?

You do not need one. "Get Razer US store product reviews" drives the real razer.com pages in a browser, so it works whether or not razer.com offers an API for this.

### What information do I need to provide?

Optional: id, url, page, sort.

### What does it return?

It returns url, page, sort, rating, filters, reviews, product_id, total_pages, has_next_page, total_results.

### Do I need to be logged in to razer.com?

No. It only uses pages of razer.com that are reachable without signing in.

### Does it change anything on razer.com, or only read data?

It only reads. It looks things up on razer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/razer.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/razer.com/get-product-reviews
