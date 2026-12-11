# Remove a line from the expert.de cart

Automatically remove a line from the expert.de cart on expert.de. Removes one line from the shopping cart of the browser on expert.de, the German electronics shop (no sign-in), by its cart line id as add_to_cart and list_cart_items return it, as the trash button of the cart page does. Returns the line removed and the cart after the removal: its lines, item count and subtotal in EUR. A line id that the cart does not hold fails with an error that lists the lines of the cart. Run it on the browser that holds the cart, a managed browser in Germany (browser cloud, country DE) like add_to_cart.

- Site: expert.de
- Address: `reduck/expert.de/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.de/remove_from_cart
```

## Input

- `cart_item_id` (string, required): The id of the cart line to remove, as add_to_cart and list_cart_items return it.

## Output

- `items` (array, required): The lines of the cart after the removal, in its order. Empty when the cart is empty.
- `removed` (any, required): The line removed, as the cart held it before the removal.
- `currency` (string | null, required): ISO 4217 code (EUR).
- `cart_subtotal` (number | null, required): The total of the cart after the removal, gross, in currency, before shipping.
- `cart_item_count` (integer, required): The number of items in the cart after the removal, all lines together.

## FAQ

### What does "Remove a line from the expert.de cart" do?

Removes one line from the shopping cart of the browser on expert.de, the German electronics shop (no sign-in), by its cart line id as add_to_cart and list_cart_items return it, as the trash button of the cart page does. Returns the line removed and the cart after the removal: its lines, item count and subtotal in EUR. A line id that the cart does not hold fails with an error that lists the lines of the cart. Run it on the browser that holds the cart, a managed browser in Germany (browser cloud, country DE) like add_to_cart.

### How do I automatically remove a line from the expert.de cart on expert.de?

Ask an AI agent connected to Reduck to run reduck/expert.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/remove_from_cart

### Is there a expert.de API to remove a line from the expert.de cart?

You do not need one. "Remove a line from the expert.de cart" drives the real expert.de pages in a browser, so it works whether or not expert.de offers an API for this.

### What information do I need to provide?

Required: cart_item_id.

### What does it return?

It returns items, removed, currency, cart_subtotal, cart_item_count.

### Do I need to be logged in to expert.de?

No. It only uses pages of expert.de that are reachable without signing in.

### Does it change anything on expert.de, or only read data?

It makes changes on expert.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.de/remove_from_cart
