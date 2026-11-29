# Get a Wayfair product

Automatically get a Wayfair product on wayfair.com. Get one Wayfair.com product from its listing id (e.g. W005759455, as search-products returns it) or its product page link: name, brand, listing id, price, previous price, currency, stock status, rating, review count, delivery estimate, images and the url. Run it from a US browser (managed, region us-east-1). A listing Wayfair does not know fails with a clear error.

- Site: wayfair.com
- Address: `reduck/wayfair.com/get-product`
- Updated: 2026-11-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/wayfair.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/wayfair.com/get-product
```

## Input

- `product` (string, required): A Wayfair listing id (e.g. W005759455) or a wayfair.com product page link (/pdp/...).

## Output

- `url` (string, required)
- `name` (string, required)
- `listing_id` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): Current price (the sale price when one applies).
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): Delivery estimate as shown, e.g. Get it by Fri, Nov 27.
- `was_price` (number | null, optional): Struck-through previous price, when shown.
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): Wayfair's stock code, e.g. IN_STOCK, OUT_OF_STOCK.

## FAQ

### What does "Get a Wayfair product" do?

Get one Wayfair.com product from its listing id (e.g. W005759455, as search-products returns it) or its product page link: name, brand, listing id, price, previous price, currency, stock status, rating, review count, delivery estimate, images and the url. Run it from a US browser (managed, region us-east-1). A listing Wayfair does not know fails with a clear error.

### How do I automatically get a Wayfair product on wayfair.com?

Ask an AI agent connected to Reduck to run reduck/wayfair.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/wayfair.com/get-product

### Is there a wayfair.com API to get a Wayfair product?

You do not need one. "Get a Wayfair product" drives the real wayfair.com pages in a browser, so it works whether or not wayfair.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, images, rating, currency, delivery, was_price, listing_id, review_count, stock_status.

### Do I need to be logged in to wayfair.com?

No. It only uses pages of wayfair.com that are reachable without signing in.

### Does it change anything on wayfair.com, or only read data?

It only reads. It looks things up on wayfair.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/wayfair.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/wayfair.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/wayfair.com/get-product
