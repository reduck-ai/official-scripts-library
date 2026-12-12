# Get MSI US store product reviews

Automatically get MSI US store product reviews on msi.com. Read the customer reviews of one product of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) from its product id (as search-products, list_deals and get-product return it): the rating snapshot (count of reviews per star, and the average of each aspect such as Performance, Feature, Value, Reliability), then every review with its star rating, author, date, title, text, the answers to the store's questions (primary and secondary use) and its aspect ratings. Optionally only the reviews of one star rating, as the store's snapshot filter does. A product with no review returns reviews empty; an unknown product id is refused.

- Site: msi.com
- Address: `reduck/msi.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/msi.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/msi.com/get-product-reviews
```

## Input

- `product_id` (string, required): The store's product id, for example 1708 (product_id of search-products, list_deals or get-product).
- `rating` (integer, optional): Only the reviews with this many stars, 1 to 5, as the store's rating snapshot filters them. Omit for all reviews.

## Output

- `reviews` (array, required)
- `product_id` (string, required)
- `url` (string, optional)
- `title` (string | null, optional)
- `aspects` (array, optional)
- `distribution` (array, optional): The stars that have at least one review, with their count, as the snapshot links them.
- `review_count` (integer, optional)
- `rating_filter` (integer | null, optional)

## FAQ

### What does "Get MSI US store product reviews" do?

Read the customer reviews of one product of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) from its product id (as search-products, list_deals and get-product return it): the rating snapshot (count of reviews per star, and the average of each aspect such as Performance, Feature, Value, Reliability), then every review with its star rating, author, date, title, text, the answers to the store's questions (primary and secondary use) and its aspect ratings. Optionally only the reviews of one star rating, as the store's snapshot filter does. A product with no review returns reviews empty; an unknown product id is refused.

### How do I automatically get MSI US store product reviews on msi.com?

Ask an AI agent connected to Reduck to run reduck/msi.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/get-product-reviews

### Is there a msi.com API to get MSI US store product reviews?

You do not need one. "Get MSI US store product reviews" drives the real msi.com pages in a browser, so it works whether or not msi.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: rating.

### What does it return?

It returns url, title, aspects, reviews, product_id, distribution, review_count, rating_filter.

### Do I need to be logged in to msi.com?

No. It only uses pages of msi.com that are reachable without signing in.

### Does it change anything on msi.com, or only read data?

It only reads. It looks things up on msi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/msi.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/msi.com/get-product-reviews
