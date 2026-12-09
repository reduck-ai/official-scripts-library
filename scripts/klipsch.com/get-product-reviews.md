# Get Klipsch product reviews

Automatically get Klipsch product reviews on klipsch.com. Read the customer reviews of one product of Klipsch.com's US store, one page of 8 at a time, as the product page's reviews panel shows them. Give the product's URL or id (from get-product or list_deals), a page number and a sort. Each review has its id, rating, title, text, the reviewer's nickname and location, date, whether the reviewer recommends the product, helpful and not helpful votes, pros, cons, badges, photos, syndication source and Klipsch's responses. total_results is the number of written reviews; has_next_page says when to stop. A product with no review returns an empty list. A product that does not exist fails with a user error. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

- Site: klipsch.com
- Address: `reduck/klipsch.com/get-product-reviews`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/klipsch.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/klipsch.com/get-product-reviews
```

## Input

- `id` (string, optional): The part of the product URL after /products/, for example the-three-plus (the id of get-product). Give url or id.
- `url` (string, optional): The product's page, for example https://www.klipsch.com/products/the-three-plus. Give url or id.
- `page` (integer, optional): The page of reviews, 8 a page. has_next_page says when to stop.
- `sort` (string, optional): rating:desc (highest rating first, the panel's default), rating:asc (lowest first), submissiontime:desc (newest first), submissiontime:asc (oldest first), totalpositivefeedbackcount:desc (most helpful first).

## Output

- `id` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `sku` (string | null, optional): Klipsch's part number whose reviews these are.
- `sort` (string, optional)
- `page_size` (integer, optional)
- `total_results` (integer | null, optional): The number of written reviews of the product.

## FAQ

### What does "Get Klipsch product reviews" do?

Read the customer reviews of one product of Klipsch.com's US store, one page of 8 at a time, as the product page's reviews panel shows them. Give the product's URL or id (from get-product or list_deals), a page number and a sort. Each review has its id, rating, title, text, the reviewer's nickname and location, date, whether the reviewer recommends the product, helpful and not helpful votes, pros, cons, badges, photos, syndication source and Klipsch's responses. total_results is the number of written reviews; has_next_page says when to stop. A product with no review returns an empty list. A product that does not exist fails with a user error. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

### How do I automatically get Klipsch product reviews on klipsch.com?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/get-product-reviews

### Is there a klipsch.com API to get Klipsch product reviews?

You do not need one. "Get Klipsch product reviews" drives the real klipsch.com pages in a browser, so it works whether or not klipsch.com offers an API for this.

### What information do I need to provide?

Optional: id, url, page, sort.

### What does it return?

It returns id, sku, url, page, sort, reviews, page_size, has_next_page, total_results.

### Do I need to be logged in to klipsch.com?

No. It only uses pages of klipsch.com that are reachable without signing in.

### Does it change anything on klipsch.com, or only read data?

It only reads. It looks things up on klipsch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/klipsch.com/get-product-reviews
