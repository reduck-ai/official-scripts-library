# List the Boost Mobile cart

Automatically list the Boost Mobile cart on boostmobile.com. List what the Boost Mobile cart of this browser holds (no sign-in), line by line as the cart page shows it: each line's device with its options and price, and the items that come with it (plan, SIM, device protection) with their type, price and quantity. Also returns the cart's subtotal and item count. An empty cart returns no lines.

- Site: boostmobile.com
- Address: `reduck/boostmobile.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boostmobile.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/list_cart_items
```

## Input

It takes no input.

## Output

- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number | null, required): In USD, as the cart counts it.
- `item_count` (integer | null, required): The count of the cart icon.

## FAQ

### What does "List the Boost Mobile cart" do?

List what the Boost Mobile cart of this browser holds (no sign-in), line by line as the cart page shows it: each line's device with its options and price, and the items that come with it (plan, SIM, device protection) with their type, price and quantity. Also returns the cart's subtotal and item count. An empty cart returns no lines.

### How do I automatically list the Boost Mobile cart on boostmobile.com?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/list_cart_items

### Is there a boostmobile.com API to list the Boost Mobile cart?

You do not need one. "List the Boost Mobile cart" drives the real boostmobile.com pages in a browser, so it works whether or not boostmobile.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns lines, currency, subtotal, item_count.

### Do I need to be logged in to boostmobile.com?

No. It only uses pages of boostmobile.com that are reachable without signing in.

### Does it change anything on boostmobile.com, or only read data?

It only reads. It looks things up on boostmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boostmobile.com/list_cart_items
