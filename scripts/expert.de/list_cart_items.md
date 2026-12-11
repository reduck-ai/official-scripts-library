# List the expert.de cart

Automatically list the expert.de cart on expert.de. Lists the lines of the shopping cart of the browser on expert.de, the German electronics shop (no sign-in), as its cart page shows them: for each line its id, the product's webcode, article id, name and URL, the quantity, the unit price in EUR, the protection plan added with it, the availability and the delivery time; and the cart's item count and subtotal. An empty cart returns no lines. Run it on a managed browser in Germany (browser cloud, country DE), like add_to_cart.

- Site: expert.de
- Address: `reduck/expert.de/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.de/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The lines of the cart, in its order. Empty when the cart is empty.
- `currency` (string | null, required): ISO 4217 code (EUR).
- `cart_subtotal` (number | null, required): The total of the cart, gross, in currency, before shipping.
- `cart_item_count` (integer, required): The number of items in the cart, all lines together.

## FAQ

### What does "List the expert.de cart" do?

Lists the lines of the shopping cart of the browser on expert.de, the German electronics shop (no sign-in), as its cart page shows them: for each line its id, the product's webcode, article id, name and URL, the quantity, the unit price in EUR, the protection plan added with it, the availability and the delivery time; and the cart's item count and subtotal. An empty cart returns no lines. Run it on a managed browser in Germany (browser cloud, country DE), like add_to_cart.

### How do I automatically list the expert.de cart on expert.de?

Ask an AI agent connected to Reduck to run reduck/expert.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/list_cart_items

### Is there a expert.de API to list the expert.de cart?

You do not need one. "List the expert.de cart" drives the real expert.de pages in a browser, so it works whether or not expert.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, cart_subtotal, cart_item_count.

### Do I need to be logged in to expert.de?

No. It only uses pages of expert.de that are reachable without signing in.

### Does it change anything on expert.de, or only read data?

It only reads. It looks things up on expert.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.de/list_cart_items
