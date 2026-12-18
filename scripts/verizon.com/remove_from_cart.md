# Remove a line from the Verizon cart

Automatically remove a line from the Verizon cart on verizon.com. Remove one line (its device) from the guest cart of a signed-out visitor on Verizon, by its line id (newLine1, newLine2… as add_to_cart and list_cart_items return it), the way the cart page's "Remove this line" does. Returns the line removed and the cart after the removal: its remaining lines (same fields as list_cart_items), item count, due today and due monthly in US dollars. A line id the cart does not have, or an empty cart, is refused with the lines it has. Run it in the browser whose cart add_to_cart filled. Verizon blocks its shop pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: verizon.com
- Address: `reduck/verizon.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/verizon.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/verizon.com/remove_from_cart
```

## Input

- `line_id` (string, required): The cart line to remove, e.g. newLine2, as add_to_cart (line.line_id) and list_cart_items (items[].line_id) return it.

## Output

- `items` (array, required): The cart's lines after the removal.
- `removed` (object, required): The line as the cart held it before the removal.
- `currency` (string, optional): USD.
- `due_today` (number | null, optional): What the cart says is due today, after the removal.
- `cart_count` (integer | null, optional): Devices and accessories left in the cart.
- `due_monthly` (number | null, optional): What the cart says is due each month, after the removal.

## FAQ

### What does "Remove a line from the Verizon cart" do?

Remove one line (its device) from the guest cart of a signed-out visitor on Verizon, by its line id (newLine1, newLine2… as add_to_cart and list_cart_items return it), the way the cart page's "Remove this line" does. Returns the line removed and the cart after the removal: its remaining lines (same fields as list_cart_items), item count, due today and due monthly in US dollars. A line id the cart does not have, or an empty cart, is refused with the lines it has. Run it in the browser whose cart add_to_cart filled. Verizon blocks its shop pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically remove a line from the Verizon cart on verizon.com?

Ask an AI agent connected to Reduck to run reduck/verizon.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/remove_from_cart

### Is there a verizon.com API to remove a line from the Verizon cart?

You do not need one. "Remove a line from the Verizon cart" drives the real verizon.com pages in a browser, so it works whether or not verizon.com offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns items, removed, currency, due_today, cart_count, due_monthly.

### Do I need to be logged in to verizon.com?

No. It only uses pages of verizon.com that are reachable without signing in.

### Does it change anything on verizon.com, or only read data?

It makes changes on verizon.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/verizon.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/verizon.com/remove_from_cart
