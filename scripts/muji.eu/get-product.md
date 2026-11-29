# Get MUJI Europe product

Automatically get MUJI Europe product on muji.eu. Read one product of a MUJI Europe shop (France, Germany or United Kingdom, chosen with market) by product id, variant id (variant:number) or link: name, SKU, brand, description, link, price and list price, currency, availability, images, and every variant with its variant id to pass to Add MUJI Europe product to cart, its SKU, its options as the shop names them (for example color and size), its price and whether it is in stock. Ids belong to one shop. A product the shop does not have, or a link of another shop than market, fails with an error that says so.

- Site: muji.eu
- Address: `reduck/muji.eu/get-product`
- Updated: 2026-11-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/muji.eu/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/muji.eu/get-product
```

## Input

- `product` (string, required): Product id (a number, for example 4139), variant id as variant:<number> (for example variant:609879) or a link to a product page of the same shop, as returned by Search MUJI Europe products.
- `market` (string, optional): The MUJI Europe shop: france (EUR), germany (EUR) or uk (GBP). Ids belong to one shop.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `market` (string, required)
- `currency` (string | null, required)
- `variants` (array, required)
- `available` (boolean, required)
- `image_urls` (array, required)
- `list_price` (number | null, required)
- `product_id` (string, required)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)

## FAQ

### What does "Get MUJI Europe product" do?

Read one product of a MUJI Europe shop (France, Germany or United Kingdom, chosen with market) by product id, variant id (variant:number) or link: name, SKU, brand, description, link, price and list price, currency, availability, images, and every variant with its variant id to pass to Add MUJI Europe product to cart, its SKU, its options as the shop names them (for example color and size), its price and whether it is in stock. Ids belong to one shop. A product the shop does not have, or a link of another shop than market, fails with an error that says so.

### How do I automatically get MUJI Europe product on muji.eu?

Ask an AI agent connected to Reduck to run reduck/muji.eu/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/get-product

### Is there a muji.eu API to get MUJI Europe product?

You do not need one. "Get MUJI Europe product" drives the real muji.eu pages in a browser, so it works whether or not muji.eu offers an API for this.

### What information do I need to provide?

Required: product. Optional: market.

### What does it return?

It returns sku, url, name, brand, price, market, currency, variants, available, image_urls, list_price, product_id, description, availability.

### Do I need to be logged in to muji.eu?

No. It only uses pages of muji.eu that are reachable without signing in.

### Does it change anything on muji.eu, or only read data?

It only reads. It looks things up on muji.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/muji.eu/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/muji.eu/get-product
