# Get Aaron's product reviews

Automatically get Aaron's product reviews on aarons.com. Read the customer reviews of one Aaron's (rent-to-own) product, from its URL or its SKU, 8 per page as the product's reviews panel shows them, with the panel's sort orders (most relevant, most helpful, highest or lowest rating, most recent) and its star filter. Returns each review's rating, title, text, date, author, location, whether the reviewer recommends the product, helpful and not-helpful votes, badges, photo links and, for a review first posted elsewhere, its source site; plus the product's overall rating, review count, recommend count and star distribution, the number of reviews that match the sort and filter, and whether a next page exists (pass page to continue). A product with no reviews returns reviews empty. Ratings-only submissions without text are not listed, as on the panel. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers.

- Site: aarons.com
- Address: `reduck/aarons.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product-reviews
```

## Input

- `sku` (string, optional): Aaron's item id, e.g. 7301F0C, as Search Aaron's products and Get Aaron's product return it. Give url or sku.
- `url` (string, optional): The product page on www.aarons.com, e.g. https://www.aarons.com/7301F0C.html. Give url or sku.
- `page` (integer, optional): Page of 8 reviews, from 1. Continue while has_more is true, with the same sort and ratings.
- `sort` (string, optional): The panel's sort: relevancy = Most Relevant, mostHelpful = Most Helpful, positive = Highest to Lowest Rating, negative = Lowest to Highest Rating, mostRecent = Most Recent.
- `ratings` (array, optional): Keep only the reviews with these star ratings (the panel's Rating filter, several allowed). Omit for all.

## Output

- `sku` (string, required): Aaron's item id of the product read.
- `url` (string, required): The product page read.
- `page` (integer, required)
- `reviews` (array, required)
- `has_more` (boolean, required): True when a next page exists.
- `page_size` (integer, required): Reviews per page (8).
- `total_results` (integer, required): Number of written reviews that match the star filter.
- `sort` (string, optional): The sort applied.
- `title` (string | null, optional): Product name as the reviews panel gives it.
- `ratings` (array, optional): The star ratings kept, empty for all.
- `review_count` (integer | null, optional): Number of reviews of the product, ratings-only ones included.
- `overall_rating` (number | null, optional): Average rating out of 5, one decimal; null without reviews.
- `recommended_count` (integer | null, optional): Number of reviewers who recommend the product.
- `rating_distribution` (array, optional): Number of reviews per star rating, 5 stars first.

## FAQ

### What does "Get Aaron's product reviews" do?

Read the customer reviews of one Aaron's (rent-to-own) product, from its URL or its SKU, 8 per page as the product's reviews panel shows them, with the panel's sort orders (most relevant, most helpful, highest or lowest rating, most recent) and its star filter. Returns each review's rating, title, text, date, author, location, whether the reviewer recommends the product, helpful and not-helpful votes, badges, photo links and, for a review first posted elsewhere, its source site; plus the product's overall rating, review count, recommend count and star distribution, the number of reviews that match the sort and filter, and whether a next page exists (pass page to continue). A product with no reviews returns reviews empty. Ratings-only submissions without text are not listed, as on the panel. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers.

### How do I automatically get Aaron's product reviews on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product-reviews

### Is there a aarons.com API to get Aaron's product reviews?

You do not need one. "Get Aaron's product reviews" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, page, sort, ratings.

### What does it return?

It returns sku, url, page, sort, title, ratings, reviews, has_more, page_size, review_count, total_results, overall_rating, recommended_count, rating_distribution.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It only reads. It looks things up on aarons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/get-product-reviews
