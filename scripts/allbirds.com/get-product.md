# Get Allbirds product

Automatically get Allbirds product on allbirds.com. Get the details of one Allbirds product: price, stock, description, images and every size.

- Site: allbirds.com
- Address: `reduck/allbirds.com/get-product`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give it the product's link or its short name in the link. Use it to check a price, a sale or which sizes are in stock. Each size comes with its own price and stock. Prices are in the currency the store shows the browser, US dollars in the US. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allbirds.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allbirds.com/get-product
```

## Input

- `product` (string, required): The product handle (womens-tree-runners-navy-night) or its allbirds.com link.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number, required)
- `handle` (string, required)
- `variants` (array, required)
- `type` (string, optional)
- `brand` (string | null, optional)
- `images` (array, optional)
- `options` (array, optional)
- `currency` (string, optional)
- `in_stock` (boolean, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Allbirds product" do?

Get one product of the Allbirds store (allbirds.com) by its handle or link: name, price, list price when on sale, stock, description, images, options and every variant (size) with its variant_id, price and stock. Prices are in the currency the store shows this browser (USD in the US). A product the store does not have fails with an error.

### How do I automatically get Allbirds product on allbirds.com?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/get-product

### Is there a allbirds.com API to get Allbirds product?

You do not need one. "Get Allbirds product" drives the real allbirds.com pages in a browser, so it works whether or not allbirds.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, type, brand, price, handle, images, options, currency, in_stock, variants, image_url, list_price, description.

### Do I need to be logged in to allbirds.com?

No. It only uses pages of allbirds.com that are reachable without signing in.

### Does it change anything on allbirds.com, or only read data?

It only reads. It looks things up on allbirds.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allbirds.com/get-product
