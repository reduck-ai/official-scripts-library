# List Truffaut cart items

Automatically list Truffaut cart items on truffaut.com. List the items in the shopping cart of this browser on the Truffaut French store (truffaut.com): the item count, the items total in euros (taxes included, delivery not included), the currency, and each line with its line id, product id, offer id (null for a product Truffaut sells itself), name, seller, quantity, unit price and line price. Works as a guest, with no account: the cart lives in the browser, so a new browser has an empty cart. An empty cart returns an empty list.

- Site: truffaut.com
- Address: `reduck/truffaut.com/list_cart_items`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/truffaut.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/truffaut.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Units in the cart.
- `lines` (array, required)
- `total` (number, required): Items total in euros, taxes included, delivery not included.
- `currency` (string, required)

## FAQ

### What does "List Truffaut cart items" do?

List the items in the shopping cart of this browser on the Truffaut French store (truffaut.com): the item count, the items total in euros (taxes included, delivery not included), the currency, and each line with its line id, product id, offer id (null for a product Truffaut sells itself), name, seller, quantity, unit price and line price. Works as a guest, with no account: the cart lives in the browser, so a new browser has an empty cart. An empty cart returns an empty list.

### How do I automatically list Truffaut cart items on truffaut.com?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/list_cart_items

### Is there a truffaut.com API to list Truffaut cart items?

You do not need one. "List Truffaut cart items" drives the real truffaut.com pages in a browser, so it works whether or not truffaut.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency.

### Do I need to be logged in to truffaut.com?

No. It only uses pages of truffaut.com that are reachable without signing in.

### Does it change anything on truffaut.com, or only read data?

It only reads. It looks things up on truffaut.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/truffaut.com/list_cart_items
