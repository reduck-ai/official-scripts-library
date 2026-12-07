# List Gymshark cart items

Automatically list Gymshark cart items on gymshark.com. List what is in the Gymshark bag of this browser, with the size, quantity and price of each line.

- Site: gymshark.com
- Address: `reduck/gymshark.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

It works on the Gymshark US store, with prices in US dollars. Use it to review the bag before you change it. Each line also has the check code to pass to Remove from Gymshark cart. A browser with no bag gives no lines. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gymshark.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gymshark.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)

## FAQ

### What does "List Gymshark cart items" do?

List the lines of this browser's Gymshark US (www.gymshark.com) bag: product, size, quantity, unit and line price in USD, and the line_id and review_hash that Remove from Gymshark cart needs. A browser with no bag returns no lines.

### How do I automatically list Gymshark cart items on gymshark.com?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/list_cart_items

### Is there a gymshark.com API to list Gymshark cart items?

You do not need one. "List Gymshark cart items" drives the real gymshark.com pages in a browser, so it works whether or not gymshark.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to gymshark.com?

No. It only uses pages of gymshark.com that are reachable without signing in.

### Does it change anything on gymshark.com, or only read data?

It only reads. It looks things up on gymshark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gymshark.com/list_cart_items
