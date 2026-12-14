# List the Reebelo cart items

Automatically list the Reebelo cart items on reebelo.com. Lists the items in the cart of the browser on Reebelo US (reebelo.com, refurbished and new tech), as its cart page shows them: one item per SKU with its SKU id (for remove_from_cart and get-product), title, options, quantity, lowest unit price, subtotal and the sellers that ship it, plus the number of units, the subtotal and the currency of the cart. Works without sign-in: the cart belongs to the browser. An empty cart returns items empty. Opening the cart page can let Reebelo lower a quantity that its sellers no longer have in stock, as it does for a person.

- Site: reebelo.com
- Address: `reduck/reebelo.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reebelo.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reebelo.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The items of the cart, one per SKU, in the order of the cart.
- `currency` (string, required): The currency code, USD.
- `subtotal` (number | null, required): The cart subtotal, in currency, buyer protection fees included.
- `cart_count` (integer, required): The number of units in the cart.

## FAQ

### What does "List the Reebelo cart items" do?

Lists the items in the cart of the browser on Reebelo US (reebelo.com, refurbished and new tech), as its cart page shows them: one item per SKU with its SKU id (for remove_from_cart and get-product), title, options, quantity, lowest unit price, subtotal and the sellers that ship it, plus the number of units, the subtotal and the currency of the cart. Works without sign-in: the cart belongs to the browser. An empty cart returns items empty. Opening the cart page can let Reebelo lower a quantity that its sellers no longer have in stock, as it does for a person.

### How do I automatically list the Reebelo cart items on reebelo.com?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/list_cart_items

### Is there a reebelo.com API to list the Reebelo cart items?

You do not need one. "List the Reebelo cart items" drives the real reebelo.com pages in a browser, so it works whether or not reebelo.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, subtotal, cart_count.

### Do I need to be logged in to reebelo.com?

No. It only uses pages of reebelo.com that are reachable without signing in.

### Does it change anything on reebelo.com, or only read data?

It only reads. It looks things up on reebelo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reebelo.com/list_cart_items
