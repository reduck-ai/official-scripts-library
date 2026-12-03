# Get Bombas product

Automatically get Bombas product on bombas.com. Get the details of one Bombas product: price, stock, description, images and every color and size.

- Site: bombas.com
- Address: `reduck/bombas.com/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

It works on the Bombas US store, with prices in US dollars. Give it the product's link or its short name in the link. Use it to check a price, a sale or which colors and sizes are in stock. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/get-product
```

## Input

- `product` (string, required): The product handle (womens-classic-marls-ankle) or its bombas.com link.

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

### What does "Get Bombas product" do?

Get one product of the Bombas US store (bombas.com) by its handle or link: name, price in USD, list price when on sale, stock, description, images, options (color, size) and every variant with its variant_id, color, size, price and stock. A product the store does not have fails with an error.

### How do I automatically get Bombas product on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/get-product

### Is there a bombas.com API to get Bombas product?

You do not need one. "Get Bombas product" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, type, brand, price, handle, images, options, currency, in_stock, variants, image_url, list_price, description.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It only reads. It looks things up on bombas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/get-product
