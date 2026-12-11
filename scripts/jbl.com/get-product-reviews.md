# Get JBL US product reviews

Automatically get JBL US product reviews on jbl.com. Read the customer reviews of one product of JBL's US store (www.jbl.com), from its URL or its id (product id such as TUNE530BT or variant SKU, as search-products and get-product return them), one page of 30 at a time, in the sort orders of the store's reviews panel (highest rating first by default, lowest first, most recent). Returns the total number of reviews, has_next_page, the average rating, the count per star, and each review with id, title, text, stars, nickname, location, date, recommended, helpful and not-helpful votes, the site it was syndicated from, and its photos. A product without reviews returns total 0 and no reviews. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

- Site: jbl.com
- Address: `reduck/jbl.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbl.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbl.com/get-product-reviews
```

## Input

- `id` (string, optional): Product id (e.g. TUNE530BT) or variant SKU (e.g. JBLT530BTWHTAM).
- `url` (string, optional): Product page on www.jbl.com, e.g. https://www.jbl.com/TUNE530BT.html.
- `page` (integer, optional): Page of reviews, 30 a page. has_next_page says when to stop.
- `sort` (string, optional): Order of the reviews panel: rating-desc (Highest to Lowest Rating, the store's default), rating-asc (Lowest to Highest Rating), most-recent.

## Output

- `url` (string, required): The product page read.
- `page` (integer, required)
- `sort` (string, required)
- `total` (integer, required): Number of reviews with text the panel lists.
- `rating` (number | null, required): Average stars out of 5.
- `reviews` (array, required): The reviews of the page, in the sort order.
- `requested` (string, required): The url or id passed in.
- `variant_id` (string | null, required): SKU of the variant the product page shows.
- `review_count` (integer | null, required): Number of reviews counted in the rating.
- `has_next_page` (boolean, required): True when more reviews follow this page.
- `rating_distribution` (object, required): Reviews per star, e.g. {"5_star": 91}.

## FAQ

### What does "Get JBL US product reviews" do?

Read the customer reviews of one product of JBL's US store (www.jbl.com), from its URL or its id (product id such as TUNE530BT or variant SKU, as search-products and get-product return them), one page of 30 at a time, in the sort orders of the store's reviews panel (highest rating first by default, lowest first, most recent). Returns the total number of reviews, has_next_page, the average rating, the count per star, and each review with id, title, text, stars, nickname, location, date, recommended, helpful and not-helpful votes, the site it was syndicated from, and its photos. A product without reviews returns total 0 and no reviews. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

### How do I automatically get JBL US product reviews on jbl.com?

Ask an AI agent connected to Reduck to run reduck/jbl.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/get-product-reviews

### Is there a jbl.com API to get JBL US product reviews?

You do not need one. "Get JBL US product reviews" drives the real jbl.com pages in a browser, so it works whether or not jbl.com offers an API for this.

### What information do I need to provide?

Optional: id, url, page, sort.

### What does it return?

It returns url, page, sort, total, rating, reviews, requested, variant_id, review_count, has_next_page, rating_distribution.

### Do I need to be logged in to jbl.com?

No. It only uses pages of jbl.com that are reachable without signing in.

### Does it change anything on jbl.com, or only read data?

It only reads. It looks things up on jbl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbl.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbl.com/get-product-reviews
