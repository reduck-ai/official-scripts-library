# List the Cricket Wireless cart

Automatically list the Cricket Wireless cart on cricketwireless.com. List the lines of the Cricket Wireless guest cart: for each line its id, type, the phone's SKU, name, brand, color and capacity, its device price, its plan when one is set, the line total and the quantity (one phone per line); then the order id, subtotal and total. When the cart is empty, items is empty and message gives what the page says. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as add_to_cart: Cricket refuses a guest cart to other browsers, and a guest cart lives only in the browser that filled it.

- Site: cricketwireless.com
- Address: `reduck/cricketwireless.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cricketwireless.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/list_cart_items
```

## Input

It takes no input.

## Output

- `url` (string, required)
- `items` (array, required): The lines of the cart, in the page's order.
- `cart_count` (integer, required)
- `total` (number | null, optional): In USD, before taxes.
- `message` (string | null, optional): What the page says when the cart is empty.
- `currency` (string, optional)
- `order_id` (string | null, optional): Cricket's id of the guest order; null when the cart is empty.
- `subtotal` (number | null, optional): In USD.

## FAQ

### What does "List the Cricket Wireless cart" do?

List the lines of the Cricket Wireless guest cart: for each line its id, type, the phone's SKU, name, brand, color and capacity, its device price, its plan when one is set, the line total and the quantity (one phone per line); then the order id, subtotal and total. When the cart is empty, items is empty and message gives what the page says. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as add_to_cart: Cricket refuses a guest cart to other browsers, and a guest cart lives only in the browser that filled it.

### How do I automatically list the Cricket Wireless cart on cricketwireless.com?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/list_cart_items

### Is there a cricketwireless.com API to list the Cricket Wireless cart?

You do not need one. "List the Cricket Wireless cart" drives the real cricketwireless.com pages in a browser, so it works whether or not cricketwireless.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, items, total, message, currency, order_id, subtotal, cart_count.

### Do I need to be logged in to cricketwireless.com?

No. It only uses pages of cricketwireless.com that are reachable without signing in.

### Does it change anything on cricketwireless.com, or only read data?

It only reads. It looks things up on cricketwireless.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cricketwireless.com/list_cart_items
