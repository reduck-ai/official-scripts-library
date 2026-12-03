# Get AJIO product

Automatically get AJIO product on ajio.com. Get the full details of one AJIO product: price in Indian rupees, discount, description, images and stock for each size.

- Site: ajio.com
- Address: `reduck/ajio.com/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy, or to compare prices. Give the product's code or its link. You also get the other colours of the product, with their codes, and the stock level of each size. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajio.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajio.com/get-product
```

## Input

- `product` (string, required): The product code (e.g. 704004700_navy) or an ajio.com product link.

## Output

- `url` (string, required)
- `code` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `currency` (string, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `colors` (array, optional)
- `images` (array, optional)
- `details` (array, optional)
- `category` (string | null, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get AJIO product" do?

Get one AJIO (ajio.com, India) product by its code (e.g. 704004700_navy, as Search AJIO products gives it) or its product link: name, brand, link, price and price before discount in Indian rupees, discount, colour, category, description, details (fabric, fit…), images, the other colours of the product with their codes, and every size with its SKU, price, stock level and whether it is in stock. An unknown product fails with an error that says so.

### How do I automatically get AJIO product on ajio.com?

Ask an AI agent connected to Reduck to run reduck/ajio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/get-product

### Is there a ajio.com API to get AJIO product?

You do not need one. "Get AJIO product" drives the real ajio.com pages in a browser, so it works whether or not ajio.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, code, name, brand, color, price, sizes, colors, images, details, category, currency, discount, in_stock, list_price, description.

### Do I need to be logged in to ajio.com?

No. It only uses pages of ajio.com that are reachable without signing in.

### Does it change anything on ajio.com, or only read data?

It only reads. It looks things up on ajio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajio.com/get-product
