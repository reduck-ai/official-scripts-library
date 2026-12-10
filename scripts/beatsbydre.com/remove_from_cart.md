# Remove a product from the Beats by Dre US bag

Automatically remove a product from the Beats by Dre US bag on beatsbydre.com. Remove one line (all its units) from the bag of this browser on Beats by Dre's US site (www.beatsbydre.com), with the bag page's own Remove button. Give the line's SKU, as List the items in the Beats by Dre US bag returns it (e.g. MUW23LL/A; the part before the slash also works). Returns the line removed (SKU, name, color, quantity) and the bag afterwards: its lines with SKU and quantity, the line count and the unit count. A SKU that is not in the bag fails with a user error that lists the SKUs the bag holds, and nothing changes. Works as a guest: the bag lives in this browser.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/remove_from_cart
```

## Input

- `sku` (string, required): The SKU of the bag line to remove, from List the items in the Beats by Dre US bag, e.g. MUW23LL/A (MUW23 also works).

## Output

- `items` (array, required)
- `removed` (object, required)
- `item_count` (integer, required)
- `total_quantity` (integer, required)

## FAQ

### What does "Remove a product from the Beats by Dre US bag" do?

Remove one line (all its units) from the bag of this browser on Beats by Dre's US site (www.beatsbydre.com), with the bag page's own Remove button. Give the line's SKU, as List the items in the Beats by Dre US bag returns it (e.g. MUW23LL/A; the part before the slash also works). Returns the line removed (SKU, name, color, quantity) and the bag afterwards: its lines with SKU and quantity, the line count and the unit count. A SKU that is not in the bag fails with a user error that lists the SKUs the bag holds, and nothing changes. Works as a guest: the bag lives in this browser.

### How do I automatically remove a product from the Beats by Dre US bag on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/remove_from_cart

### Is there a beatsbydre.com API to remove a product from the Beats by Dre US bag?

You do not need one. "Remove a product from the Beats by Dre US bag" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns items, removed, item_count, total_quantity.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It makes changes on beatsbydre.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/remove_from_cart
