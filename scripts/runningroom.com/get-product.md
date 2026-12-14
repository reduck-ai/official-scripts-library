# Get Running Room product

Automatically get Running Room product on runningroom.com. Get the full details of one Running Room Canada product: prices, stock and every variant.

- Site: runningroom.com
- Address: `reduck/runningroom.com/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Give it the product's key or link. You get its SKU, name, price range and sale price in Canadian dollars, stock, description, images and categories, and each colour and size variant with its own SKU, price and stock. Pass a variant's SKU to Add to Running Room cart. An unknown product fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/runningroom.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/runningroom.com/get-product
```

## Input

- `product` (string, required): The product's key (from Search Running Room products) or a ca.shop.runningroom.com product link.

## Output

- `key` (string, required)
- `sku` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `currency` (string, required)
- `variants` (array, required)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `in_stock` (boolean, optional)
- `price_max` (number | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Running Room product" do?

Get one product of the Running Room Canada store (ca.shop.runningroom.com) by its key or product link: SKU, name, link, lowest and highest price and price before a sale in Canadian dollars, whether it is in stock, description, images, categories, and every variant (colour, size) with its SKU (pass it to Add to Running Room cart), price and stock. An unknown product fails with an error that says so.

### How do I automatically get Running Room product on runningroom.com?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/get-product

### Is there a runningroom.com API to get Running Room product?

You do not need one. "Get Running Room product" drives the real runningroom.com pages in a browser, so it works whether or not runningroom.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns key, sku, url, name, brand, price, images, currency, in_stock, variants, price_max, categories, list_price, description.

### Do I need to be logged in to runningroom.com?

No. It only uses pages of runningroom.com that are reachable without signing in.

### Does it change anything on runningroom.com, or only read data?

It only reads. It looks things up on runningroom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/runningroom.com/get-product
