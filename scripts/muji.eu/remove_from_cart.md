# Remove MUJI Europe product from cart

Automatically remove MUJI Europe product from cart on muji.eu. Remove a product from the guest cart of this browser in a MUJI Europe shop (France, Germany or United Kingdom, chosen with market), whatever its quantity, and return what is left: the item count, the cart total, its currency and each line with its line id, product id, variant id (offerId), name, seller, quantity, unit price and line price, plus removed. Pass a variant id (variant:number) to remove one variant, or a product id or link to remove every variant of that product. A product that is not in the cart gives removed false and the cart unchanged, not an error.

- Site: muji.eu
- Address: `reduck/muji.eu/remove_from_cart`
- Updated: 2026-11-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/muji.eu/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/muji.eu/remove_from_cart
```

## Input

- `product` (string, required): Variant id as variant:<number> to remove one variant, or product id (a number) or link to remove every variant of that product.
- `market` (string, optional): The MUJI Europe shop: france (EUR), germany (EUR) or uk (GBP). Each shop has its own cart.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `removed` (boolean, required)
- `currency` (string | null, required)

## FAQ

### What does "Remove MUJI Europe product from cart" do?

Remove a product from the guest cart of this browser in a MUJI Europe shop (France, Germany or United Kingdom, chosen with market), whatever its quantity, and return what is left: the item count, the cart total, its currency and each line with its line id, product id, variant id (offerId), name, seller, quantity, unit price and line price, plus removed. Pass a variant id (variant:number) to remove one variant, or a product id or link to remove every variant of that product. A product that is not in the cart gives removed false and the cart unchanged, not an error.

### How do I automatically remove MUJI Europe product from cart on muji.eu?

Ask an AI agent connected to Reduck to run reduck/muji.eu/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/remove_from_cart

### Is there a muji.eu API to remove MUJI Europe product from cart?

You do not need one. "Remove MUJI Europe product from cart" drives the real muji.eu pages in a browser, so it works whether or not muji.eu offers an API for this.

### What information do I need to provide?

Required: product. Optional: market.

### What does it return?

It returns count, lines, total, removed, currency.

### Do I need to be logged in to muji.eu?

No. It only uses pages of muji.eu that are reachable without signing in.

### Does it change anything on muji.eu, or only read data?

It makes changes on muji.eu, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/muji.eu/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/muji.eu/remove_from_cart
