# Get Gymshark product

Automatically get Gymshark product on gymshark.com. Get the details of one Gymshark product: colour, price, stock, fit, images and every size.

- Site: gymshark.com
- Address: `reduck/gymshark.com/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

It works on the Gymshark US store, with prices in US dollars. Give it the product's link or its short name in the link. Use it to check a price, a sale or which sizes are in stock. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gymshark.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gymshark.com/get-product
```

## Input

- `product` (string, required): The product handle (gymshark-whitney-leggings-leggings-black-aw26) or its gymshark.com link.

## Output

- `url` (string, required)
- `name` (string, required)
- `sizes` (array, required)
- `handle` (string, required)
- `fit` (string | null, optional)
- `type` (string | null, optional)
- `price` (number | null, optional)
- `colour` (string | null, optional)
- `images` (array, optional)
- `category` (string | null, optional)
- `currency` (string, optional)
- `in_stock` (boolean, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Gymshark product" do?

Get one product of the Gymshark US store (www.gymshark.com) by its handle or link: name, colour, price in USD, list price when on sale, stock, description, images, fit and every size with its variant_id and stock. A product the store does not have fails with an error.

### How do I automatically get Gymshark product on gymshark.com?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/get-product

### Is there a gymshark.com API to get Gymshark product?

You do not need one. "Get Gymshark product" drives the real gymshark.com pages in a browser, so it works whether or not gymshark.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns fit, url, name, type, price, sizes, colour, handle, images, category, currency, in_stock, image_url, list_price, description.

### Do I need to be logged in to gymshark.com?

No. It only uses pages of gymshark.com that are reachable without signing in.

### Does it change anything on gymshark.com, or only read data?

It only reads. It looks things up on gymshark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gymshark.com/get-product
