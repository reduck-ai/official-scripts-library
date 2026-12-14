# List SKIMS cart items

Automatically list SKIMS cart items on skims.com. List what is in the SKIMS cart of this browser, with the size, quantity and price of each line.

- Site: skims.com
- Address: `reduck/skims.com/list_cart_items`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

It works on the SKIMS US store. Use it to review the cart before you change it. Each line also has the check code to pass to Remove from SKIMS cart. A browser with no cart gives no lines. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skims.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skims.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)

## FAQ

### What does "List SKIMS cart items" do?

List the lines of this browser's SKIMS US (skims.com) cart: product, variant, quantity, unit and line price in the cart's currency, and the line_id and review_hash that Remove from SKIMS cart needs. A browser with no cart returns no lines.

### How do I automatically list SKIMS cart items on skims.com?

Ask an AI agent connected to Reduck to run reduck/skims.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/list_cart_items

### Is there a skims.com API to list SKIMS cart items?

You do not need one. "List SKIMS cart items" drives the real skims.com pages in a browser, so it works whether or not skims.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to skims.com?

No. It only uses pages of skims.com that are reachable without signing in.

### Does it change anything on skims.com, or only read data?

It only reads. It looks things up on skims.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skims.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skims.com/list_cart_items
