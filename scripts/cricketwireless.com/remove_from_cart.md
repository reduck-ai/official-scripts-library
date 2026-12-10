# Remove a line from the Cricket Wireless cart

Automatically remove a line from the Cricket Wireless cart on cricketwireless.com. Remove one line (a phone and its plan) from the Cricket Wireless guest cart, by its line id from list_cart_items or add_to_cart, as the cart's Delete button does after its confirmation. Returns the removed line id, the order id and the number of lines left. A line id the cart does not hold is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the browser whose cart holds the line: Cricket refuses a guest cart to other browsers, and a guest cart lives only in the browser that filled it.

- Site: cricketwireless.com
- Address: `reduck/cricketwireless.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cricketwireless.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/remove_from_cart
```

## Input

- `line_id` (string, required): The id of the cart line to remove, from list_cart_items or add_to_cart.

## Output

- `order_id` (string, required): Cricket's id of the guest order the line was in.
- `cart_count` (integer, required): How many lines the cart holds after the removal.
- `removed_line_id` (string, required)
- `url` (string, optional)

## FAQ

### What does "Remove a line from the Cricket Wireless cart" do?

Remove one line (a phone and its plan) from the Cricket Wireless guest cart, by its line id from list_cart_items or add_to_cart, as the cart's Delete button does after its confirmation. Returns the removed line id, the order id and the number of lines left. A line id the cart does not hold is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the browser whose cart holds the line: Cricket refuses a guest cart to other browsers, and a guest cart lives only in the browser that filled it.

### How do I automatically remove a line from the Cricket Wireless cart on cricketwireless.com?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/remove_from_cart

### Is there a cricketwireless.com API to remove a line from the Cricket Wireless cart?

You do not need one. "Remove a line from the Cricket Wireless cart" drives the real cricketwireless.com pages in a browser, so it works whether or not cricketwireless.com offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns url, order_id, cart_count, removed_line_id.

### Do I need to be logged in to cricketwireless.com?

No. It only uses pages of cricketwireless.com that are reachable without signing in.

### Does it change anything on cricketwireless.com, or only read data?

It makes changes on cricketwireless.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cricketwireless.com/remove_from_cart
