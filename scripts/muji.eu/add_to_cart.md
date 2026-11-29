# Add MUJI Europe product to cart

Automatically add MUJI Europe product to cart on muji.eu. Add a product of a MUJI Europe shop (France, Germany or United Kingdom, chosen with market; each shop has its own cart) to the guest cart of this browser, with a quantity from 1 to 10, and return the cart as the shop holds it afterwards: the item count, the cart total, its currency and each line with its line id, product id, variant id (offerId), name, seller, quantity, unit price and line price. Pass a variant id (variant:number), or a product id or link with option values (for example color and size, as Get MUJI Europe product lists them). A product with one variant needs no options. A variant that is out of stock, options the product does not have, or a link that is not a product fails with an error. Nothing is paid or ordered.

- Site: muji.eu
- Address: `reduck/muji.eu/add_to_cart`
- Updated: 2026-11-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/muji.eu/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/muji.eu/add_to_cart
```

## Input

- `product` (string, required): Variant id as variant:<number> (for example variant:609879), product id (a number) or a link to a product page of the same shop, as returned by Search MUJI Europe products or Get MUJI Europe product.
- `market` (string, optional): The MUJI Europe shop: france (EUR), germany (EUR) or uk (GBP). Ids belong to one shop.
- `options` (array, optional): Option values that name one variant, as Get MUJI Europe product lists them (for example ["Gris Moyen", "M"]). Needed with a product id or link when the product has several variants; not used with a variant id.
- `quantity` (integer, optional): Number of units to add, 1 to 10.

## Output

- `name` (string | null, required)
- `added` (integer, required)
- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `offerId` (string, required)
- `currency` (string | null, required)
- `productId` (string, required)

## FAQ

### What does "Add MUJI Europe product to cart" do?

Add a product of a MUJI Europe shop (France, Germany or United Kingdom, chosen with market; each shop has its own cart) to the guest cart of this browser, with a quantity from 1 to 10, and return the cart as the shop holds it afterwards: the item count, the cart total, its currency and each line with its line id, product id, variant id (offerId), name, seller, quantity, unit price and line price. Pass a variant id (variant:number), or a product id or link with option values (for example color and size, as Get MUJI Europe product lists them). A product with one variant needs no options. A variant that is out of stock, options the product does not have, or a link that is not a product fails with an error. Nothing is paid or ordered.

### How do I automatically add MUJI Europe product to cart on muji.eu?

Ask an AI agent connected to Reduck to run reduck/muji.eu/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/add_to_cart

### Is there a muji.eu API to add MUJI Europe product to cart?

You do not need one. "Add MUJI Europe product to cart" drives the real muji.eu pages in a browser, so it works whether or not muji.eu offers an API for this.

### What information do I need to provide?

Required: product. Optional: market, options, quantity.

### What does it return?

It returns name, added, count, lines, total, offerId, currency, productId.

### Do I need to be logged in to muji.eu?

No. It only uses pages of muji.eu that are reachable without signing in.

### Does it change anything on muji.eu, or only read data?

It makes changes on muji.eu, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/muji.eu/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/muji.eu/add_to_cart
