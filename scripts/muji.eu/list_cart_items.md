# List MUJI Europe cart items

Automatically list MUJI Europe cart items on muji.eu. List the items in the guest cart of this browser in a MUJI Europe shop (France, Germany or United Kingdom, chosen with market; each shop has its own cart), as the shop holds it: the item count, the cart total after discounts and before delivery, its currency, and each line with its line id, product id, variant id (offerId), name, seller, quantity, unit price and line price. No sign-in is needed. An empty cart returns no lines and a count of 0.

- Site: muji.eu
- Address: `reduck/muji.eu/list_cart_items`
- Updated: 2026-11-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/muji.eu/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/muji.eu/list_cart_items
```

## Input

- `market` (string, optional): The MUJI Europe shop whose cart to read: france (EUR), germany (EUR) or uk (GBP).

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `currency` (string | null, required)

## FAQ

### What does "List MUJI Europe cart items" do?

List the items in the guest cart of this browser in a MUJI Europe shop (France, Germany or United Kingdom, chosen with market; each shop has its own cart), as the shop holds it: the item count, the cart total after discounts and before delivery, its currency, and each line with its line id, product id, variant id (offerId), name, seller, quantity, unit price and line price. No sign-in is needed. An empty cart returns no lines and a count of 0.

### How do I automatically list MUJI Europe cart items on muji.eu?

Ask an AI agent connected to Reduck to run reduck/muji.eu/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/list_cart_items

### Is there a muji.eu API to list MUJI Europe cart items?

You do not need one. "List MUJI Europe cart items" drives the real muji.eu pages in a browser, so it works whether or not muji.eu offers an API for this.

### What information do I need to provide?

Optional: market.

### What does it return?

It returns count, lines, total, currency.

### Do I need to be logged in to muji.eu?

No. It only uses pages of muji.eu that are reachable without signing in.

### Does it change anything on muji.eu, or only read data?

It only reads. It looks things up on muji.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/muji.eu/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/muji.eu/list_cart_items
