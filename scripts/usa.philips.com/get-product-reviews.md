# Get Philips US product reviews

Automatically get Philips US product reviews on usa.philips.com. Read the customer reviews of one product of the Philips US store (usa.philips.com) from its URL or model number (from get-product or search-products), 100 at a time in the order the product page's reviews panel uses (highest rating first, then the most recently changed), optionally only those of one star rating, as the panel's star filters do. Each review has its id, the model number it was written for (Philips shares reviews across the colors and versions of one product), star rating, title, text, nickname, location, submission date, whether the reviewer recommends it, helpful and not helpful votes, photos and the syndication source. total_results is the number of reviews for that filter; pass next_page back as page, it is null on the last page. A product with no review returns an empty list.

- Site: usa.philips.com
- Address: `reduck/usa.philips.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/usa.philips.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/get-product-reviews
```

## Input

- `sku` (string, optional): The model number, for example HX9990/12. Give url or sku.
- `url` (string, optional): The product page. Give url or sku.
- `page` (integer, optional): Page of 100 reviews, from next_page of the previous call.
- `rating` (integer, optional): Only the reviews with this many stars, as the panel's star filter. Omit for all.

## Output

- `sku` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `url` (string, optional)
- `next_page` (integer | null, optional)
- `total_results` (integer | null, optional): For the star filter given.

## FAQ

### What does "Get Philips US product reviews" do?

Read the customer reviews of one product of the Philips US store (usa.philips.com) from its URL or model number (from get-product or search-products), 100 at a time in the order the product page's reviews panel uses (highest rating first, then the most recently changed), optionally only those of one star rating, as the panel's star filters do. Each review has its id, the model number it was written for (Philips shares reviews across the colors and versions of one product), star rating, title, text, nickname, location, submission date, whether the reviewer recommends it, helpful and not helpful votes, photos and the syndication source. total_results is the number of reviews for that filter; pass next_page back as page, it is null on the last page. A product with no review returns an empty list.

### How do I automatically get Philips US product reviews on usa.philips.com?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/get-product-reviews

### Is there a usa.philips.com API to get Philips US product reviews?

You do not need one. "Get Philips US product reviews" drives the real usa.philips.com pages in a browser, so it works whether or not usa.philips.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, page, rating.

### What does it return?

It returns sku, url, page, reviews, next_page, total_results.

### Do I need to be logged in to usa.philips.com?

No. It only uses pages of usa.philips.com that are reachable without signing in.

### Does it change anything on usa.philips.com, or only read data?

It only reads. It looks things up on usa.philips.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/usa.philips.com/get-product-reviews
