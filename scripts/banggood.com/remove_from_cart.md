# Remove item from Banggood cart

Automatically remove item from Banggood cart on banggood.com. Remove one line (all its quantity) from the Banggood cart of this browser (no sign-in needed), by the cart line id that list_cart_items or add_to_cart returns. It confirms Banggood's delete dialog as a person would. Returns the line removed and how many lines stay in the cart. A line that is not in the cart is refused with an error and nothing is changed. The cart lives in the browser, so run it in the same browser as add_to_cart.

- Site: banggood.com
- Address: `reduck/banggood.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/banggood.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/banggood.com/remove_from_cart
```

## Input

- `cart_id` (string, required): The line's cart_id from list_cart_items or add_to_cart, e.g. 2034441{2577}287830.

## Output

- `cart_id` (string, required)
- `removed` (boolean, required): True when Banggood took the removal and the line left the cart.
- `product_id` (string, required)
- `remaining_count` (integer, required)
- `quantity` (integer | null, optional)

## FAQ

### What does "Remove item from Banggood cart" do?

Remove one line (all its quantity) from the Banggood cart of this browser (no sign-in needed), by the cart line id that list_cart_items or add_to_cart returns. It confirms Banggood's delete dialog as a person would. Returns the line removed and how many lines stay in the cart. A line that is not in the cart is refused with an error and nothing is changed. The cart lives in the browser, so run it in the same browser as add_to_cart.

### How do I automatically remove item from Banggood cart on banggood.com?

Ask an AI agent connected to Reduck to run reduck/banggood.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/remove_from_cart

### Is there a banggood.com API to remove item from Banggood cart?

You do not need one. "Remove item from Banggood cart" drives the real banggood.com pages in a browser, so it works whether or not banggood.com offers an API for this.

### What information do I need to provide?

Required: cart_id.

### What does it return?

It returns cart_id, removed, quantity, product_id, remaining_count.

### Do I need to be logged in to banggood.com?

No. It only uses pages of banggood.com that are reachable without signing in.

### Does it change anything on banggood.com, or only read data?

It makes changes on banggood.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/banggood.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/banggood.com/remove_from_cart
