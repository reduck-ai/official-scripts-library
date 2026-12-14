# Get SHEIN product reviews

Automatically get SHEIN product reviews on shein.com. The customer reviews of one SHEIN US (us.shein.com) product, from its URL or goods id, in the site's default order, up to `limit` (20 by default, up to 500): each review's rating, text, date, masked reviewer name, colour and size bought, fit verdict and size info (height, body shape...), helpful votes and photos, plus the product's average rating, review count, fit summary and review tags. SHEIN groups the reviews of all the colours of a product: reviewed_goods_id says which one each review is about. `complete` is false when `limit` stopped the list before its end. A product with no review returns an empty list.

- Site: shein.com
- Address: `reduck/shein.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shein.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shein.com/get-product-reviews
```

## Input

- `product` (string, required): The product's URL on us.shein.com (…-p-<goods id>.html), or its goods id, e.g. '269304669' (the `id` of Search SHEIN products).
- `limit` (integer, optional): How many reviews to return, in the site's default order (Recommend). SHEIN loads them 20 at a time.

## Output

- `product` (object, required)
- `reviews` (array, required)
- `complete` (boolean, required): False when `limit` stopped the list before the last review.

## FAQ

### What does "Get SHEIN product reviews" do?

The customer reviews of one SHEIN US (us.shein.com) product, from its URL or goods id, in the site's default order, up to `limit` (20 by default, up to 500): each review's rating, text, date, masked reviewer name, colour and size bought, fit verdict and size info (height, body shape...), helpful votes and photos, plus the product's average rating, review count, fit summary and review tags. SHEIN groups the reviews of all the colours of a product: reviewed_goods_id says which one each review is about. `complete` is false when `limit` stopped the list before its end. A product with no review returns an empty list.

### How do I automatically get SHEIN product reviews on shein.com?

Ask an AI agent connected to Reduck to run reduck/shein.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/get-product-reviews

### Is there a shein.com API to get SHEIN product reviews?

You do not need one. "Get SHEIN product reviews" drives the real shein.com pages in a browser, so it works whether or not shein.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: limit.

### What does it return?

It returns product, reviews, complete.

### Do I need to be logged in to shein.com?

No. It only uses pages of shein.com that are reachable without signing in.

### Does it change anything on shein.com, or only read data?

It only reads. It looks things up on shein.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shein.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shein.com/get-product-reviews
