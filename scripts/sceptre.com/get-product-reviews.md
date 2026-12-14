# Get Sceptre product reviews

Automatically get Sceptre product reviews on sceptre.com. Read the reviews of one product of the Sceptre US store, from its product id or URL, one page of up to 20 at a time, newest first, as the product's Reviews tab loads them. Returns the product's average rating and review count, and each review's stars, title, text, reviewer name, date and the other store it was imported from (Amazon, Walmart) when the store marks it. has_next_page is false on the last page; a page past the last one returns no review. A product with no review returns an empty list. An unknown id is refused.

- Site: sceptre.com
- Address: `reduck/sceptre.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sceptre.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sceptre.com/get-product-reviews
```

## Input

- `product` (string, required): The product id (for example 610, as search-products and get-product return it) or the URL of the product page on sceptre.com.
- `page` (integer, optional): The page of reviews, from 1 (20 reviews a page). has_next_page says when to stop.

## Output

- `page` (integer, required)
- `product` (object, required)
- `reviews` (array, required): The reviews of this page, in the store's order (newest first).
- `has_next_page` (boolean, required): True when the store has another page of reviews after this one.

## FAQ

### What does "Get Sceptre product reviews" do?

Read the reviews of one product of the Sceptre US store, from its product id or URL, one page of up to 20 at a time, newest first, as the product's Reviews tab loads them. Returns the product's average rating and review count, and each review's stars, title, text, reviewer name, date and the other store it was imported from (Amazon, Walmart) when the store marks it. has_next_page is false on the last page; a page past the last one returns no review. A product with no review returns an empty list. An unknown id is refused.

### How do I automatically get Sceptre product reviews on sceptre.com?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/get-product-reviews

### Is there a sceptre.com API to get Sceptre product reviews?

You do not need one. "Get Sceptre product reviews" drives the real sceptre.com pages in a browser, so it works whether or not sceptre.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page.

### What does it return?

It returns page, product, reviews, has_next_page.

### Do I need to be logged in to sceptre.com?

No. It only uses pages of sceptre.com that are reachable without signing in.

### Does it change anything on sceptre.com, or only read data?

It only reads. It looks things up on sceptre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sceptre.com/get-product-reviews
