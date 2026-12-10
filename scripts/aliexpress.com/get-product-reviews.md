# Get AliExpress product reviews

Automatically get AliExpress product reviews on aliexpress.com. Fetch the reviews of one AliExpress product, from its id or its product page link (as Search AliExpress products and List AliExpress deals return them), on the United States store in English. Returns the product's rating, rating count, review count and the count of ratings per star, then up to count reviews in AliExpress's default order, page by page as its reviews panel loads them: each review's id, rating out of 5, text as the page shows it (translated into English) and original text, date, reviewer as AliExpress masks the name, reviewer country, variant bought with its sku id, images, helpful votes, the reviewer's additional review and the delivery service. complete is true when every review was read. A product with no review returns an empty list. An unknown product fails with an error.

- Site: aliexpress.com
- Address: `reduck/aliexpress.com/get-product-reviews`
- Updated: 2026-12-09 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aliexpress.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/get-product-reviews
```

## Input

- `product` (string, required): AliExpress product id (e.g. 1005006609803679, or a US store id such as 3256806423488927) or the link of a product page (https://www.aliexpress.com/item/<id>.html, any country site).
- `count` (integer, optional): The most reviews to return. AliExpress loads them 20 at a time, so a large count takes longer.

## Output

- `product` (object, required)
- `reviews` (array, required)
- `complete` (boolean, required): True when every review of the product was read; false when count stopped the reading first.

## FAQ

### What does "Get AliExpress product reviews" do?

Fetch the reviews of one AliExpress product, from its id or its product page link (as Search AliExpress products and List AliExpress deals return them), on the United States store in English. Returns the product's rating, rating count, review count and the count of ratings per star, then up to count reviews in AliExpress's default order, page by page as its reviews panel loads them: each review's id, rating out of 5, text as the page shows it (translated into English) and original text, date, reviewer as AliExpress masks the name, reviewer country, variant bought with its sku id, images, helpful votes, the reviewer's additional review and the delivery service. complete is true when every review was read. A product with no review returns an empty list. An unknown product fails with an error.

### How do I automatically get AliExpress product reviews on aliexpress.com?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/get-product-reviews

### Is there a aliexpress.com API to get AliExpress product reviews?

You do not need one. "Get AliExpress product reviews" drives the real aliexpress.com pages in a browser, so it works whether or not aliexpress.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: count.

### What does it return?

It returns product, reviews, complete.

### Do I need to be logged in to aliexpress.com?

No. It only uses pages of aliexpress.com that are reachable without signing in.

### Does it change anything on aliexpress.com, or only read data?

It only reads. It looks things up on aliexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aliexpress.com/get-product-reviews
