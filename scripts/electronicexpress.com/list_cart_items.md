# List Electronic Express cart items

Automatically list Electronic Express cart items on electronicexpress.com. List the items in the Electronic Express shopping cart of this browser (no sign-in needed), as the cart page shows them: for each line its cart line id (for remove_from_cart), catalog id, URL, title, brand, model, options such as Color, quantity, unit price, price before the discount, line total and the limit per customer; plus the item count, subtotal, savings, shipping estimate and order total. An empty cart returns an empty list.

- Site: electronicexpress.com
- Address: `reduck/electronicexpress.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronicexpress.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `savings` (number | null, optional)
- `currency` (string, optional)
- `subtotal` (number | null, optional): Before savings, as the order summary shows it.
- `item_count` (integer | null, optional)
- `order_total` (number | null, optional)
- `subtotal_text` (string | null, optional)
- `shipping_estimate` (number | null, optional)
- `subtotal_after_savings` (number | null, optional)

## FAQ

### What does "List Electronic Express cart items" do?

List the items in the Electronic Express shopping cart of this browser (no sign-in needed), as the cart page shows them: for each line its cart line id (for remove_from_cart), catalog id, URL, title, brand, model, options such as Color, quantity, unit price, price before the discount, line total and the limit per customer; plus the item count, subtotal, savings, shipping estimate and order total. An empty cart returns an empty list.

### How do I automatically list Electronic Express cart items on electronicexpress.com?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/list_cart_items

### Is there a electronicexpress.com API to list Electronic Express cart items?

You do not need one. "List Electronic Express cart items" drives the real electronicexpress.com pages in a browser, so it works whether or not electronicexpress.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, savings, currency, subtotal, item_count, order_total, subtotal_text, shipping_estimate, subtotal_after_savings.

### Do I need to be logged in to electronicexpress.com?

No. It only uses pages of electronicexpress.com that are reachable without signing in.

### Does it change anything on electronicexpress.com, or only read data?

It only reads. It looks things up on electronicexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronicexpress.com/list_cart_items
