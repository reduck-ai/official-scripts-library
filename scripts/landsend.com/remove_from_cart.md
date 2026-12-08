# Remove a product from the Lands' End cart

Automatically remove a product from the Lands' End cart on landsend.com. Remove items from your Lands' End shopping bag and get the bag back.

- Site: landsend.com
- Address: `reduck/landsend.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Remove one line, or every line of one product. If nothing matches, nothing changes and the answer says so. You get the lines left and the subtotal in US dollars. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/landsend.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/landsend.com/remove_from_cart
```

## Input

- `lineId` (string, required): Id of the line to remove, from List the items in the Lands' End cart.

## Output

- `count` (integer, required): Number of units in the bag.
- `lines` (array, required)
- `total` (number | null, required): Item subtotal in US dollars, before promotion codes, shipping and tax.
- `removed` (boolean, required): True when lines were removed; false when no line matched.

## FAQ

### What does "Remove a product from the Lands' End cart" do?

Remove lines from the Lands' End (landsend.com, US) shopping bag of this browser and return the bag as the site holds it afterwards. Give lineId to remove one line, or offerId to remove every line of that sku, whatever its quantity. Both come from List the items in the Lands' End cart. Returns removed (true when lines were removed, false when no line matched, and then nothing is changed), the number of units, the item subtotal before promotion codes, shipping and tax, and each line left with its line id, product number, offer id, name, seller, quantity, unit price and line price in US dollars. Works as a guest, with no account.

### How do I automatically remove a product from the Lands' End cart on landsend.com?

Ask an AI agent connected to Reduck to run reduck/landsend.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/remove_from_cart

### Is there a landsend.com API to remove a product from the Lands' End cart?

You do not need one. "Remove a product from the Lands' End cart" drives the real landsend.com pages in a browser, so it works whether or not landsend.com offers an API for this.

### What information do I need to provide?

Required: lineId.

### What does it return?

It returns count, lines, total, removed.

### Do I need to be logged in to landsend.com?

No. It only uses pages of landsend.com that are reachable without signing in.

### Does it change anything on landsend.com, or only read data?

It makes changes on landsend.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/landsend.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/landsend.com/remove_from_cart
