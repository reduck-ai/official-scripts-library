# List the Microsoft Store US cart

Automatically list the Microsoft Store US cart on microsoft.com. Read the Microsoft Store US cart of this browser, without sign-in: each line with product id, SKU id, title, quantity, unit price, unit price before discount and line price, plus the cart number, the item subtotal before taxes and the savings in USD. An empty cart returns an empty list.

- Site: microsoft.com
- Address: `reduck/microsoft.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microsoft.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microsoft.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `cart_id` (string | null, optional)
- `savings` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): Item subtotal before taxes.

## FAQ

### What does "List the Microsoft Store US cart" do?

Read the Microsoft Store US cart of this browser, without sign-in: each line with product id, SKU id, title, quantity, unit price, unit price before discount and line price, plus the cart number, the item subtotal before taxes and the savings in USD. An empty cart returns an empty list.

### How do I automatically list the Microsoft Store US cart on microsoft.com?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/list_cart_items

### Is there a microsoft.com API to list the Microsoft Store US cart?

You do not need one. "List the Microsoft Store US cart" drives the real microsoft.com pages in a browser, so it works whether or not microsoft.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, cart_id, savings, currency, subtotal.

### Do I need to be logged in to microsoft.com?

No. It only uses pages of microsoft.com that are reachable without signing in.

### Does it change anything on microsoft.com, or only read data?

It only reads. It looks things up on microsoft.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microsoft.com/list_cart_items
