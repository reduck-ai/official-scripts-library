# Remove a line from the Boost Mobile cart

Automatically remove a line from the Boost Mobile cart on boostmobile.com. Remove one line (a phone with its plan, SIM and protection) from the Boost Mobile cart of this browser (no sign-in), as the cart page's trash button does. The line is named by its id: add_to_cart's added.item_id, or a line's package_id from list_cart_items. An id the cart does not hold fails with an error that lists the lines it holds. Returns the id removed and the lines left.

- Site: boostmobile.com
- Address: `reduck/boostmobile.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boostmobile.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/remove_from_cart
```

## Input

- `item_id` (string, required): The line's id: add_to_cart's added.item_id, or list_cart_items' package_id.

## Output

- `removed` (string, required)
- `lines_left` (array, required)
- `item_count` (integer | null, optional)

## FAQ

### What does "Remove a line from the Boost Mobile cart" do?

Remove one line (a phone with its plan, SIM and protection) from the Boost Mobile cart of this browser (no sign-in), as the cart page's trash button does. The line is named by its id: add_to_cart's added.item_id, or a line's package_id from list_cart_items. An id the cart does not hold fails with an error that lists the lines it holds. Returns the id removed and the lines left.

### How do I automatically remove a line from the Boost Mobile cart on boostmobile.com?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/remove_from_cart

### Is there a boostmobile.com API to remove a line from the Boost Mobile cart?

You do not need one. "Remove a line from the Boost Mobile cart" drives the real boostmobile.com pages in a browser, so it works whether or not boostmobile.com offers an API for this.

### What information do I need to provide?

Required: item_id.

### What does it return?

It returns removed, item_count, lines_left.

### Do I need to be logged in to boostmobile.com?

No. It only uses pages of boostmobile.com that are reachable without signing in.

### Does it change anything on boostmobile.com, or only read data?

It makes changes on boostmobile.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boostmobile.com/remove_from_cart
