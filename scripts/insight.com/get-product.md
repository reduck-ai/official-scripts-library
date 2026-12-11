# Get an Insight product

Automatically get an Insight product on insight.com. Get one product of Insight (insight.com, US) from its link or its Insight part number (as search-products returns them): part number, manufacturer part number, title, description, brand, category, UNSPSC code, the Insight price and the struck-through list price in US dollars, the stock status and units in stock, whether it is discontinued, the rating and review count, the highlight lines, the full specifications and every picture. A part number Insight does not have is refused.

- Site: insight.com
- Address: `reduck/insight.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/insight.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/insight.com/get-product
```

## Input

- `product` (string, required): The product link (https://www.insight.com/en_US/shop/product/<Insight #>/...) or the Insight part number (Insight #), as search-products returns them.

## Output

- `url` (string, required)
- `product_code` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows (Your price), in US dollars; null when the site asks to call for the price.
- `title` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Out of 5; null when the product has no review.
- `unspsc` (string | null, optional)
- `category` (string | null, optional)
- `currency` (string, optional)
- `mfg_part` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The struck-through list price, in US dollars, when it is above the price.
- `description` (string | null, optional)
- `availability` (string | null, optional): As the site records it, for example inStock.
- `discontinued` (boolean | null, optional)
- `review_count` (integer | null, optional)
- `call_for_price` (boolean, optional)
- `specifications` (array, optional)
- `units_in_stock` (integer | null, optional)

## FAQ

### What does "Get an Insight product" do?

Get one product of Insight (insight.com, US) from its link or its Insight part number (as search-products returns them): part number, manufacturer part number, title, description, brand, category, UNSPSC code, the Insight price and the struck-through list price in US dollars, the stock status and units in stock, whether it is discontinued, the rating and review count, the highlight lines, the full specifications and every picture. A part number Insight does not have is refused.

### How do I automatically get an Insight product on insight.com?

Ask an AI agent connected to Reduck to run reduck/insight.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/get-product

### Is there a insight.com API to get an Insight product?

You do not need one. "Get an Insight product" drives the real insight.com pages in a browser, so it works whether or not insight.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, brand, price, title, images, rating, unspsc, category, currency, mfg_part, highlights, list_price, description, availability, discontinued, product_code, review_count, call_for_price, specifications, units_in_stock.

### Do I need to be logged in to insight.com?

No. It only uses pages of insight.com that are reachable without signing in.

### Does it change anything on insight.com, or only read data?

It only reads. It looks things up on insight.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/insight.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/insight.com/get-product
