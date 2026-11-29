# Get Zara product

Automatically get Zara product on zara.com. Get one product of the Zara France store (zara.com/fr) from its product id or its link: name, description, reference, section, and every colour with its price and old price in euros, image, link and every size with its offerId (the id that Add Zara product to cart takes), price and stock state. A product id or link that Zara does not know gives an error that tells you to search again.

- Site: zara.com
- Address: `reduck/zara.com/get-product`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zara.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zara.com/get-product
```

## Input

- `product` (string, required): Product id (such as the productId of Search Zara products) or the link of a Zara product page.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `colors` (array, required): Every colour of the product, each with every size.
- `family` (string | null, required)
- `section` (string | null, required)
- `currency` (string, required): Currency of the prices, as an ISO code (euro).
- `productId` (string, required)
- `description` (string | null, required)
- `displayReference` (string | null, required): Reference the page shows.

## FAQ

### What does "Get Zara product" do?

Get one product of the Zara France store (zara.com/fr) from its product id or its link: name, description, reference, section, and every colour with its price and old price in euros, image, link and every size with its offerId (the id that Add Zara product to cart takes), price and stock state. A product id or link that Zara does not know gives an error that tells you to search again.

### How do I automatically get Zara product on zara.com?

Ask an AI agent connected to Reduck to run reduck/zara.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zara.com/get-product

### Is there a zara.com API to get Zara product?

You do not need one. "Get Zara product" drives the real zara.com pages in a browser, so it works whether or not zara.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, colors, family, section, currency, productId, description, displayReference.

### Do I need to be logged in to zara.com?

No. It only uses pages of zara.com that are reachable without signing in.

### Does it change anything on zara.com, or only read data?

It only reads. It looks things up on zara.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zara.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zara.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zara.com/get-product
