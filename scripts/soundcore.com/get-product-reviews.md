# Get soundcore US product reviews

Automatically get soundcore US product reviews on soundcore.com. Read one page of the customer reviews of a product of the soundcore US store (soundcore.com), from its URL or its handle, as the review list of its page gives them: 5 reviews a page, with the sorts the list offers (most recent, highest or lowest rating, only pictures, pictures first, videos first, most helpful) and its filter by star rating. Each review has its rating, title, text, author as the site shows it (often initials), location, date, verified-buyer mark, helpful votes, pictures and the store's reply. Also returns the number of reviews that match, the page count and has_next_page: pass page to read the next ones. A product with no review returns an empty list. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

- Site: soundcore.com
- Address: `reduck/soundcore.com/get-product-reviews`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/soundcore.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/soundcore.com/get-product-reviews
```

## Input

- `product` (string, required): The product's URL on soundcore.com (as search-products and get-product return it), or its handle, the last part of that URL (for example p40i-a3955011).
- `page` (integer, optional): The page of reviews, 5 a page. has_next_page says when to stop.
- `sort` (string, optional): The order of the list, as its sort menu offers it; with-pictures keeps only the reviews with pictures. Omit for the list's default order (most recent).
- `rating` (integer, optional): Keep only the reviews with this number of stars.

## Output

- `url` (string, required)
- `page` (integer, required)
- `product` (string, required)
- `reviews` (array, required): The reviews of the page, in the list's order. Empty past the last page.
- `total_count` (integer, required): The number of reviews that match the filter.
- `has_next_page` (boolean, required)
- `sort` (string | null, optional)
- `rating` (integer | null, optional)
- `per_page` (integer | null, optional)
- `product_id` (string | null, optional)
- `total_pages` (integer, optional)

## FAQ

### What does "Get soundcore US product reviews" do?

Read one page of the customer reviews of a product of the soundcore US store (soundcore.com), from its URL or its handle, as the review list of its page gives them: 5 reviews a page, with the sorts the list offers (most recent, highest or lowest rating, only pictures, pictures first, videos first, most helpful) and its filter by star rating. Each review has its rating, title, text, author as the site shows it (often initials), location, date, verified-buyer mark, helpful votes, pictures and the store's reply. Also returns the number of reviews that match, the page count and has_next_page: pass page to read the next ones. A product with no review returns an empty list. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

### How do I automatically get soundcore US product reviews on soundcore.com?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/get-product-reviews

### Is there a soundcore.com API to get soundcore US product reviews?

You do not need one. "Get soundcore US product reviews" drives the real soundcore.com pages in a browser, so it works whether or not soundcore.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page, sort, rating.

### What does it return?

It returns url, page, sort, rating, product, reviews, per_page, product_id, total_count, total_pages, has_next_page.

### Do I need to be logged in to soundcore.com?

No. It only uses pages of soundcore.com that are reachable without signing in.

### Does it change anything on soundcore.com, or only read data?

It only reads. It looks things up on soundcore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/soundcore.com/get-product-reviews
