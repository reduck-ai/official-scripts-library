# Remove a line from the Sony Store Germany cart

Automatically remove a line from the Sony Store Germany cart on sony.de. Removes one line from the guest cart of the browser on the Sony Store Germany, by its entry number as add_to_cart and list_cart_items return it, with the remove button of the line on the cart page (www.sony.de/store/cart). Returns the line removed and the cart after the removal: its lines, line count, item count, subtotal and total. An entry number the cart does not hold fails with an error that lists the lines of the cart. Run it in the browser that holds the cart, like add_to_cart (a managed browser in Germany).

- Site: sony.de
- Address: `reduck/sony.de/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sony.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sony.de/remove_from_cart
```

## Input

- `entry_number` (integer, required): The number of the cart line to remove, as add_to_cart (line.entry_number) and list_cart_items return it.

## Output

- `items` (array, required): The lines of the cart after the removal. Empty when the cart is empty.
- `total` (number | null, required)
- `removed` (any, required): The line removed, as the cart held it before the removal.
- `cart_url` (string, required)
- `currency` (string | null, required): ISO 4217 code (EUR).
- `subtotal` (number | null, required)
- `item_count` (integer, required): How many items the cart holds after the removal, all lines together.
- `line_count` (integer, required)

## FAQ

### What does "Remove a line from the Sony Store Germany cart" do?

Removes one line from the guest cart of the browser on the Sony Store Germany, by its entry number as add_to_cart and list_cart_items return it, with the remove button of the line on the cart page (www.sony.de/store/cart). Returns the line removed and the cart after the removal: its lines, line count, item count, subtotal and total. An entry number the cart does not hold fails with an error that lists the lines of the cart. Run it in the browser that holds the cart, like add_to_cart (a managed browser in Germany).

### How do I automatically remove a line from the Sony Store Germany cart on sony.de?

Ask an AI agent connected to Reduck to run reduck/sony.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/remove_from_cart

### Is there a sony.de API to remove a line from the Sony Store Germany cart?

You do not need one. "Remove a line from the Sony Store Germany cart" drives the real sony.de pages in a browser, so it works whether or not sony.de offers an API for this.

### What information do I need to provide?

Required: entry_number.

### What does it return?

It returns items, total, removed, cart_url, currency, subtotal, item_count, line_count.

### Do I need to be logged in to sony.de?

No. It only uses pages of sony.de that are reachable without signing in.

### Does it change anything on sony.de, or only read data?

It makes changes on sony.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sony.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sony.de/remove_from_cart
