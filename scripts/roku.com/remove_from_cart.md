# Remove from Roku cart

Automatically remove from Roku cart on roku.com. Remove one product, all its units, from the Roku US store cart of this browser (no sign-in needed), by its SKU (list_cart_items gives the SKUs in the cart), with the remove button of the cart page. Returns the units removed and the cart as the store holds it afterwards: each line's SKU and quantity. A SKU that is not in the cart is refused, and nothing changes.

- Site: roku.com
- Address: `reduck/roku.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/roku.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/roku.com/remove_from_cart
```

## Input

- `sku` (string, required): The SKU of the cart line to remove, for example 3840R (list_cart_items gives it).

## Output

- `sku` (string, required): The SKU removed.
- `cart` (array, required): Every line of the cart as the store holds it after the removal; empty when the cart is empty.
- `removed_quantity` (integer, required): The units of the SKU the line held before the removal.
- `item_count` (integer, optional): Total units left in the cart.

## FAQ

### What does "Remove from Roku cart" do?

Remove one product, all its units, from the Roku US store cart of this browser (no sign-in needed), by its SKU (list_cart_items gives the SKUs in the cart), with the remove button of the cart page. Returns the units removed and the cart as the store holds it afterwards: each line's SKU and quantity. A SKU that is not in the cart is refused, and nothing changes.

### How do I automatically remove from Roku cart on roku.com?

Ask an AI agent connected to Reduck to run reduck/roku.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/remove_from_cart

### Is there a roku.com API to remove from Roku cart?

You do not need one. "Remove from Roku cart" drives the real roku.com pages in a browser, so it works whether or not roku.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns sku, cart, item_count, removed_quantity.

### Do I need to be logged in to roku.com?

No. It only uses pages of roku.com that are reachable without signing in.

### Does it change anything on roku.com, or only read data?

It makes changes on roku.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/roku.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/roku.com/remove_from_cart
