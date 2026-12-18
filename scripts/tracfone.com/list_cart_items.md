# List Tracfone cart items

Automatically list Tracfone cart items on tracfone.com. List the items in this browser's Tracfone.com cart, no sign-in needed: for each line its item id, product id, part number, name, kind (accessory, phone, plan…), quantity, allowed quantity, price of one and stock status, plus the cart's item count, subtotal and discounts in USD. An empty cart returns items empty.

- Site: tracfone.com
- Address: `reduck/tracfone.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tracfone.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tracfone.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines, in the cart's order.
- `cart_count` (integer, required): The sum of the quantities of every line.
- `currency` (string, optional)
- `discount` (number | null, optional)
- `subtotal` (number | null, optional): The cart's product subtotal before tax and discounts.

## FAQ

### What does "List Tracfone cart items" do?

List the items in this browser's Tracfone.com cart, no sign-in needed: for each line its item id, product id, part number, name, kind (accessory, phone, plan…), quantity, allowed quantity, price of one and stock status, plus the cart's item count, subtotal and discounts in USD. An empty cart returns items empty.

### How do I automatically list Tracfone cart items on tracfone.com?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/list_cart_items

### Is there a tracfone.com API to list Tracfone cart items?

You do not need one. "List Tracfone cart items" drives the real tracfone.com pages in a browser, so it works whether or not tracfone.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, discount, subtotal, cart_count.

### Do I need to be logged in to tracfone.com?

No. It only uses pages of tracfone.com that are reachable without signing in.

### Does it change anything on tracfone.com, or only read data?

It only reads. It looks things up on tracfone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tracfone.com/list_cart_items
