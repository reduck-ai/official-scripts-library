# List Klipsch cart items

Automatically list Klipsch cart items on klipsch.com. List the items in the cart of the browser on Klipsch.com's US store (no sign-in needed), as its cart page shows them: for each line its SKU, name, product URL and id, picture, options such as the finish when the page shows them, unit price, quantity and line subtotal in USD; plus the cart subtotal and order total. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser cloud, country US), in the browser where add_to_cart ran: Klipsch sends other countries to a local site without a shop.

- Site: klipsch.com
- Address: `reduck/klipsch.com/list_cart_items`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/klipsch.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/klipsch.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Total number of units in the cart (sum of quantities).
- `items` (array, required): The lines of the cart, in the order of the cart page.
- `currency` (string, required): Currency code, USD.
- `subtotal` (number | null, optional): Cart subtotal in USD, from the summary; null when the cart is empty or the summary did not load.
- `order_total` (number | null, optional): Order total in USD as the summary shows it (before shipping and tax are estimated).
- `subtotal_text` (string | null, optional): Cart subtotal as the page shows it.
- `order_total_text` (string | null, optional): Order total as the page shows it.

## FAQ

### What does "List Klipsch cart items" do?

List the items in the cart of the browser on Klipsch.com's US store (no sign-in needed), as its cart page shows them: for each line its SKU, name, product URL and id, picture, options such as the finish when the page shows them, unit price, quantity and line subtotal in USD; plus the cart subtotal and order total. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser cloud, country US), in the browser where add_to_cart ran: Klipsch sends other countries to a local site without a shop.

### How do I automatically list Klipsch cart items on klipsch.com?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/list_cart_items

### Is there a klipsch.com API to list Klipsch cart items?

You do not need one. "List Klipsch cart items" drives the real klipsch.com pages in a browser, so it works whether or not klipsch.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal, order_total, subtotal_text, order_total_text.

### Do I need to be logged in to klipsch.com?

No. It only uses pages of klipsch.com that are reachable without signing in.

### Does it change anything on klipsch.com, or only read data?

It only reads. It looks things up on klipsch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/klipsch.com/list_cart_items
