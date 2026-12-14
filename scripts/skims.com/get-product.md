# Get SKIMS product

Automatically get SKIMS product on skims.com. Get the details of one SKIMS product: price, stock, description, images and every size.

- Site: skims.com
- Address: `reduck/skims.com/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

It works on the SKIMS US store, with prices in US dollars. Give it the product's link or its short name in the link. Use it to check a price, a sale or which sizes are in stock. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skims.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skims.com/get-product
```

## Input

- `product` (string, required): The product handle (fits-everybody-t-shirt-onyx) or its skims.com link.

## Output

- `url` (string, required)
- `name` (string, required)
- `handle` (string, required)
- `variants` (array, required)
- `type` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `options` (array, optional)
- `currency` (string, optional)
- `in_stock` (boolean, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get SKIMS product" do?

Get one product of the SKIMS US store (skims.com) by its handle or link: name, price in USD, list price when on sale, stock, description, images, options and every variant (size, cup) with its variant_id, price and stock as the store reports it. A product the store does not have fails with an error.

### How do I automatically get SKIMS product on skims.com?

Ask an AI agent connected to Reduck to run reduck/skims.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/get-product

### Is there a skims.com API to get SKIMS product?

You do not need one. "Get SKIMS product" drives the real skims.com pages in a browser, so it works whether or not skims.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, type, brand, price, handle, images, options, currency, in_stock, variants, image_url, list_price, description.

### Do I need to be logged in to skims.com?

No. It only uses pages of skims.com that are reachable without signing in.

### Does it change anything on skims.com, or only read data?

It only reads. It looks things up on skims.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skims.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skims.com/get-product
