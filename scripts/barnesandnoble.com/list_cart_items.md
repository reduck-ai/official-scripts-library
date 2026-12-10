# List the Barnes & Noble cart

Automatically list the Barnes & Noble cart on barnesandnoble.com. List the items in the Barnes & Noble (barnesandnoble.com, US) cart of the browser, as the cart page holds them: for each, its EAN and URL, title, format, quantity, unit price, unit price before discount, line total and image; and the total quantity and subtotal of the cart. No sign-in is needed. An empty cart returns no item.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barnesandnoble.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `total_quantity` (number, required): The number of copies in the cart, all items together.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The cart subtotal before shipping and tax.

## FAQ

### What does "List the Barnes & Noble cart" do?

List the items in the Barnes & Noble (barnesandnoble.com, US) cart of the browser, as the cart page holds them: for each, its EAN and URL, title, format, quantity, unit price, unit price before discount, line total and image; and the total quantity and subtotal of the cart. No sign-in is needed. An empty cart returns no item.

### How do I automatically list the Barnes & Noble cart on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/list_cart_items

### Is there a barnesandnoble.com API to list the Barnes & Noble cart?

You do not need one. "List the Barnes & Noble cart" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, subtotal, total_quantity.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It only reads. It looks things up on barnesandnoble.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/list_cart_items
