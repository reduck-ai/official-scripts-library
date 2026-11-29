# Get World Market product

Automatically get World Market product on worldmarket.com. Get one World Market (worldmarket.com, US) product from its id or its product page link, also the id or link of one of its colors: product id, link, name, brand, rating out of 5, review count, category path, and each variant the page offers (the selected one and one per swatch or option button) with its offerId, options (for example color), price and price before the sale in US dollars, availability text, whether it can be ordered and shipped, the shipping surcharge, the most units one order can hold, and pickup stock at the store World Market picks for a new guest (pickup_store). Pass offerId to Add a product to the World Market cart. For a product with two kinds of options, only the combinations the page links to are listed. An id or link that World Market does not know fails with a message that says so.

- Site: worldmarket.com
- Address: `reduck/worldmarket.com/get-product`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/worldmarket.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/get-product
```

## Input

- `product` (string, required): Product id (the number at the end of a product link, for example 138556) or the product link.

## Output

- `id` (string, required): Product id.
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `rating` (number | null, required): Average customer rating out of 5.
- `variants` (array, required)
- `breadcrumbs` (array, required)
- `review_count` (integer | null, required)

## FAQ

### What does "Get World Market product" do?

Get one World Market (worldmarket.com, US) product from its id or its product page link, also the id or link of one of its colors: product id, link, name, brand, rating out of 5, review count, category path, and each variant the page offers (the selected one and one per swatch or option button) with its offerId, options (for example color), price and price before the sale in US dollars, availability text, whether it can be ordered and shipped, the shipping surcharge, the most units one order can hold, and pickup stock at the store World Market picks for a new guest (pickup_store). Pass offerId to Add a product to the World Market cart. For a product with two kinds of options, only the combinations the page links to are listed. An id or link that World Market does not know fails with a message that says so.

### How do I automatically get World Market product on worldmarket.com?

Ask an AI agent connected to Reduck to run reduck/worldmarket.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/get-product

### Is there a worldmarket.com API to get World Market product?

You do not need one. "Get World Market product" drives the real worldmarket.com pages in a browser, so it works whether or not worldmarket.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, rating, variants, breadcrumbs, review_count.

### Do I need to be logged in to worldmarket.com?

No. It only uses pages of worldmarket.com that are reachable without signing in.

### Does it change anything on worldmarket.com, or only read data?

It only reads. It looks things up on worldmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/worldmarket.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/worldmarket.com/get-product
