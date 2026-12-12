# List Onkyo USA cart items

Automatically list Onkyo USA cart items on onkyousa.com. List the items in the cart of the Onkyo US store (onkyo.com, formerly onkyousa.com) in this browser, with no sign-in: each line's id, SKU, name, image, unit price, quantity and line total, plus the cart's item count, subtotal, discount, grand total and currency. items is empty when the cart is empty. The cart belongs to the browser: on a new managed browser it starts empty, so add_to_cart and this script must run in the same browser (for example as a sequential chain). Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

- Site: onkyousa.com
- Address: `reduck/onkyousa.com/list_cart_items`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/onkyousa.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines, in cart order.
- `item_count` (integer, required): The number of lines in the cart.
- `cart_url` (string, optional): The cart page read.
- `currency` (string | null, optional): ISO code, USD. Null when the cart is empty.
- `discount` (number | null, optional): The discount of the cart, as the store gives it (0 or a negative amount). Null when the cart is empty.
- `subtotal` (number | null, optional): The subtotal of the cart. Null when the cart is empty.
- `items_qty` (number | null, optional): The number of units in the cart. Null when the cart is empty.
- `grand_total` (number | null, optional): The total of the cart. Null when the cart is empty.

## FAQ

### What does "List Onkyo USA cart items" do?

List the items in the cart of the Onkyo US store (onkyo.com, formerly onkyousa.com) in this browser, with no sign-in: each line's id, SKU, name, image, unit price, quantity and line total, plus the cart's item count, subtotal, discount, grand total and currency. items is empty when the cart is empty. The cart belongs to the browser: on a new managed browser it starts empty, so add_to_cart and this script must run in the same browser (for example as a sequential chain). Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

### How do I automatically list Onkyo USA cart items on onkyousa.com?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/list_cart_items

### Is there a onkyousa.com API to list Onkyo USA cart items?

You do not need one. "List Onkyo USA cart items" drives the real onkyousa.com pages in a browser, so it works whether or not onkyousa.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, cart_url, currency, discount, subtotal, items_qty, item_count, grand_total.

### Do I need to be logged in to onkyousa.com?

No. It only uses pages of onkyousa.com that are reachable without signing in.

### Does it change anything on onkyousa.com, or only read data?

It only reads. It looks things up on onkyousa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/onkyousa.com/list_cart_items
