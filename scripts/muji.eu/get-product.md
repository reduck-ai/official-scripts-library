# Get MUJI Europe product

Automatically get MUJI Europe product on muji.eu. Get one MUJI Europe product with its price, stock and variants, for France, Germany or the UK.

- Site: muji.eu
- Address: `reduck/muji.eu/get-product`
- Updated: 2026-12-12 (v7)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you add it to the cart. You choose the shop by country. You get the name, description, price, availability, images, and each variant with its options, price, stock and the id that Add MUJI Europe product to cart takes. Ids belong to one shop. No account is needed.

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
- `market` (string, required)
- `product_id` (string, required)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (null, optional): Always null: MUJI's pages show no rating.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line of the product page, in the language of the shop, with the price delivery starts from, for example Standard UK Delivery from £3.95. Furniture has its own line. Null when the page shows none.
- `variants` (array, optional)
- `available` (boolean, optional)
- `condition` (null, optional): Always null: MUJI's pages show no condition.
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line the product page draws, copied as written (for example Rupture de stock). Null when the page draws none, as for a product in stock. Never a button's words (Ajouter au panier).
- `review_count` (null, optional): Always null: MUJI's pages show no rating.
- `shipping_price` (number | null, optional): Null: MUJI gives only the price delivery starts from, in delivery. The price to pay depends on the order.
- `availability_status` (string | null, optional): The catalogue's availability status of the product, for example Available.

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

It returns sku, url, name, brand, price, images, market, rating, currency, delivery, variants, available, condition, list_price, product_id, description, availability, review_count, shipping_price, availability_status.

### Do I need to be logged in to muji.eu?

No. It only uses pages of muji.eu that are reachable without signing in.

### Does it change anything on muji.eu, or only read data?

It only reads. It looks things up on muji.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/muji.eu/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/muji.eu/get-product
