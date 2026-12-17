# Get Stradivarius product

Automatically get Stradivarius product on stradivarius.com. Get a Stradivarius France product with every colour and size, its price in euros and its stock.

- Site: stradivarius.com
- Address: `reduck/stradivarius.com/get-product`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check sizes and stock on the French store. Give it the product id or link. You also get the description, reference and old price. An unknown product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/stradivarius.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/stradivarius.com/get-product
```

## Input

- `product` (string, required): Product id or product link, from Search Stradivarius products.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros the page shows first: the lowest price of the sizes of the colour of the link (its colorId), else of the first colour.
- `colors` (array, required)
- `family` (string | null, required)
- `images` (array, required): Every picture of the colour the page shows first, in the order of the page, main picture first.
- `modelId` (string | null, required): Id of the model that holds the colours and sizes.
- `section` (string | null, required)
- `currency` (string, required): Currency of the prices, as a code (euro).
- `productId` (string, required): Id of the product.
- `reference` (string | null, required)
- `description` (string | null, required)

## FAQ

### What does "Get Stradivarius product" do?

Get one product of the Stradivarius France store (stradivarius.com/fr) from its product id or its link: name, description, reference, section, family, and every colour with its image and every size with its id, price and old price in euros and stock state. A product id or link that Stradivarius does not know gives an error that tells you to search again.

### How do I automatically get Stradivarius product on stradivarius.com?

Ask an AI agent connected to Reduck to run reduck/stradivarius.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stradivarius.com/get-product

### Is there a stradivarius.com API to get Stradivarius product?

You do not need one. "Get Stradivarius product" drives the real stradivarius.com pages in a browser, so it works whether or not stradivarius.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, price, colors, family, images, modelId, section, currency, productId, reference, description.

### Do I need to be logged in to stradivarius.com?

No. It only uses pages of stradivarius.com that are reachable without signing in.

### Does it change anything on stradivarius.com, or only read data?

It only reads. It looks things up on stradivarius.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/stradivarius.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stradivarius.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/stradivarius.com/get-product
