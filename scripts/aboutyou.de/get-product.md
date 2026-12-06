# Get About You product

Automatically get About You product on aboutyou.de. Get the details of one About You Germany product, with each colour and size, its price in euros and its stock.

- Site: aboutyou.de
- Address: `reduck/aboutyou.de/get-product`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Give it a product id or link. You get the name, brand, category, description and every variant with its price, old price, stock state, seller and image. An unknown product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aboutyou.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/get-product
```

## Input

- `product` (string, required): Product id (the number at the end of the product link) or the product link.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Null: the page shows no price for the product as a whole.
- `images` (array, required): Empty: the script does not read the pictures.
- `category` (string | null, required)
- `currency` (string | null, required): Currency of the prices, as a code (euro).
- `variants` (array, required)
- `productId` (string, required)
- `description` (string | null, required)

## FAQ

### What does "Get About You product" do?

Get one product of the About You Germany store (aboutyou.de) from its product id or its link: name, brand, category, description, and every variant (one colour in one size) with its variant id, price and old price in euros, stock state, seller, barcode and image. A product id or link that About You does not know gives an error that tells you to check it.

### How do I automatically get About You product on aboutyou.de?

Ask an AI agent connected to Reduck to run reduck/aboutyou.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/get-product

### Is there a aboutyou.de API to get About You product?

You do not need one. "Get About You product" drives the real aboutyou.de pages in a browser, so it works whether or not aboutyou.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, images, category, currency, variants, productId, description.

### Do I need to be logged in to aboutyou.de?

No. It only uses pages of aboutyou.de that are reachable without signing in.

### Does it change anything on aboutyou.de, or only read data?

It only reads. It looks things up on aboutyou.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aboutyou.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aboutyou.de/get-product
