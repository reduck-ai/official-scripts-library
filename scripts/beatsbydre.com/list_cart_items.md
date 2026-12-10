# List the items in the Beats by Dre US bag

Automatically list the items in the Beats by Dre US bag on beatsbydre.com. List the items in the bag of this browser on Beats by Dre's US site (www.beatsbydre.com), as its bag page shows them: each line with its SKU, name, color, quantity, unit price in US dollars (and the price before a discount when the site has one), product page link and picture, plus the line count, the unit count and the shipping the order summary shows. The site gives no subtotal: taxes and the total are calculated at Apple checkout. Works as a guest: the bag lives in this browser, so on a browser that does not keep the site's storage between runs it is empty. An empty bag returns no items. Lines that the site no longer sells are removed by the bag page itself and are not listed.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): In the order the bag page shows them (the last added first).
- `item_count` (integer, required)
- `total_quantity` (integer, required)
- `shipping` (string | null, optional): As the order summary shows it, e.g. FREE.

## FAQ

### What does "List the items in the Beats by Dre US bag" do?

List the items in the bag of this browser on Beats by Dre's US site (www.beatsbydre.com), as its bag page shows them: each line with its SKU, name, color, quantity, unit price in US dollars (and the price before a discount when the site has one), product page link and picture, plus the line count, the unit count and the shipping the order summary shows. The site gives no subtotal: taxes and the total are calculated at Apple checkout. Works as a guest: the bag lives in this browser, so on a browser that does not keep the site's storage between runs it is empty. An empty bag returns no items. Lines that the site no longer sells are removed by the bag page itself and are not listed.

### How do I automatically list the items in the Beats by Dre US bag on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/list_cart_items

### Is there a beatsbydre.com API to list the items in the Beats by Dre US bag?

You do not need one. "List the items in the Beats by Dre US bag" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, shipping, item_count, total_quantity.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It only reads. It looks things up on beatsbydre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/list_cart_items
