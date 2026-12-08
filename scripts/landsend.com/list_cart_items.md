# List the items in the Lands' End cart

Automatically list the items in the Lands' End cart on landsend.com. List the items in the Lands' End shopping bag, with quantity and price in US dollars, and the subtotal.

- Site: landsend.com
- Address: `reduck/landsend.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the bag before checkout. The subtotal is before promotion codes, shipping and tax, and saved for later items are not included. It reads the guest bag of this browser. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/landsend.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/landsend.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of units in the bag.
- `lines` (array, required)
- `total` (number | null, required): Item subtotal in US dollars, before promotion codes, shipping and tax.

## FAQ

### What does "List the items in the Lands' End cart" do?

List the items in the Lands' End (landsend.com, US) shopping bag of this browser, as the site holds it: for each line its line id, product number, offer id (the sku), name, seller (always Lands' End), quantity, unit price and line price in US dollars, plus the number of units and the item subtotal, before promotion codes, shipping and tax. The bag is the guest bag of the browser, so no sign-in is needed. Saved for later items are not included. An empty bag returns an empty list, a zero count and a zero total.

### How do I automatically list the items in the Lands' End cart on landsend.com?

Ask an AI agent connected to Reduck to run reduck/landsend.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/list_cart_items

### Is there a landsend.com API to list the items in the Lands' End cart?

You do not need one. "List the items in the Lands' End cart" drives the real landsend.com pages in a browser, so it works whether or not landsend.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to landsend.com?

No. It only uses pages of landsend.com that are reachable without signing in.

### Does it change anything on landsend.com, or only read data?

It only reads. It looks things up on landsend.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/landsend.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/landsend.com/list_cart_items
