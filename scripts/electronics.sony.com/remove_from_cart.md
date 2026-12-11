# Remove a line from the Sony Electronics US cart

Automatically remove a line from the Sony Electronics US cart on electronics.sony.com. Remove one line from the cart of the browser on Sony Electronics' US store (electronics.sony.com), without signing in, as its Remove button does. Give the line's number (entry_number of list_cart_items), or the product code when the cart has exactly one line of that product; give both to check the line holds that product. The store then numbers the lines that follow one lower. Returns the line removed (number, product code, quantity) and the cart after it: its lines, item count, subtotal and total. A line the cart does not have, a product code on several lines, and an empty cart are refused.

- Site: electronics.sony.com
- Address: `reduck/electronics.sony.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronics.sony.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/remove_from_cart
```

## Input

- `id` (string, optional): The product code of the line, for example wh1000xm6-b. Alone, it picks the one line of that product; with entry_number, the line must hold it.
- `entry_number` (integer, optional): The number of the line to remove, from 0, as list_cart_items gives it.

## Output

- `cart` (object, required)
- `removed` (object, required)
- `lines_before` (integer, required): How many lines the cart had before the removal.

## FAQ

### What does "Remove a line from the Sony Electronics US cart" do?

Remove one line from the cart of the browser on Sony Electronics' US store (electronics.sony.com), without signing in, as its Remove button does. Give the line's number (entry_number of list_cart_items), or the product code when the cart has exactly one line of that product; give both to check the line holds that product. The store then numbers the lines that follow one lower. Returns the line removed (number, product code, quantity) and the cart after it: its lines, item count, subtotal and total. A line the cart does not have, a product code on several lines, and an empty cart are refused.

### How do I automatically remove a line from the Sony Electronics US cart on electronics.sony.com?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/remove_from_cart

### Is there a electronics.sony.com API to remove a line from the Sony Electronics US cart?

You do not need one. "Remove a line from the Sony Electronics US cart" drives the real electronics.sony.com pages in a browser, so it works whether or not electronics.sony.com offers an API for this.

### What information do I need to provide?

Optional: id, entry_number.

### What does it return?

It returns cart, removed, lines_before.

### Do I need to be logged in to electronics.sony.com?

No. It only uses pages of electronics.sony.com that are reachable without signing in.

### Does it change anything on electronics.sony.com, or only read data?

It makes changes on electronics.sony.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronics.sony.com/remove_from_cart
