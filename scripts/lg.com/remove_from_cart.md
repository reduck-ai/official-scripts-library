# Remove from LG US cart

Automatically remove from LG US cart on lg.com. Remove one line from the cart of the browser on the LG US store (lg.com/us), without signing in: the line given by its line id (from list_cart_items or add_to_cart), or the first line of a product id. Returns the line removed and the cart as the store then holds it. A line or product that is not in the cart is refused, and nothing is removed.

- Site: lg.com
- Address: `reduck/lg.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lg.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lg.com/remove_from_cart
```

## Input

- `line_id` (string, optional): The line to remove, as list_cart_items or add_to_cart return it.
- `product_id` (string, optional): Used when line_id is not given: remove the first line of this product (for example MD09037848).

## Output

- `cart` (object, required)
- `removed` (object, required)

## FAQ

### What does "Remove from LG US cart" do?

Remove one line from the cart of the browser on the LG US store (lg.com/us), without signing in: the line given by its line id (from list_cart_items or add_to_cart), or the first line of a product id. Returns the line removed and the cart as the store then holds it. A line or product that is not in the cart is refused, and nothing is removed.

### How do I automatically remove from LG US cart on lg.com?

Ask an AI agent connected to Reduck to run reduck/lg.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/remove_from_cart

### Is there a lg.com API to remove from LG US cart?

You do not need one. "Remove from LG US cart" drives the real lg.com pages in a browser, so it works whether or not lg.com offers an API for this.

### What information do I need to provide?

Optional: line_id, product_id.

### What does it return?

It returns cart, removed.

### Do I need to be logged in to lg.com?

No. It only uses pages of lg.com that are reachable without signing in.

### Does it change anything on lg.com, or only read data?

It makes changes on lg.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lg.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lg.com/remove_from_cart
