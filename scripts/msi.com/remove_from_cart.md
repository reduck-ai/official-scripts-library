# Remove from the cart of the MSI US store

Automatically remove from the cart of the MSI US store on msi.com. Remove one line from the cart of this browser in the MSI US official store (us-store.msi.com, the shop of msi.com in the United States), signed out: by its cart id (from list_cart_items) or by its product id. Returns the line removed and the cart after the removal (lines and totals). A cart id or product id that is not in the cart is refused, and nothing is removed.

- Site: msi.com
- Address: `reduck/msi.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/msi.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/msi.com/remove_from_cart
```

## Input

- `cart_id` (string, optional): The cart_id of a line from list_cart_items. Give cart_id or product_id.
- `product_id` (string, optional): The product id of the line to remove (the first line of that product). Give cart_id or product_id.

## Output

- `cart` (object, required)
- `removed` (object, required)

## FAQ

### What does "Remove from the cart of the MSI US store" do?

Remove one line from the cart of this browser in the MSI US official store (us-store.msi.com, the shop of msi.com in the United States), signed out: by its cart id (from list_cart_items) or by its product id. Returns the line removed and the cart after the removal (lines and totals). A cart id or product id that is not in the cart is refused, and nothing is removed.

### How do I automatically remove from the cart of the MSI US store on msi.com?

Ask an AI agent connected to Reduck to run reduck/msi.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/remove_from_cart

### Is there a msi.com API to remove from the cart of the MSI US store?

You do not need one. "Remove from the cart of the MSI US store" drives the real msi.com pages in a browser, so it works whether or not msi.com offers an API for this.

### What information do I need to provide?

Optional: cart_id, product_id.

### What does it return?

It returns cart, removed.

### Do I need to be logged in to msi.com?

No. It only uses pages of msi.com that are reachable without signing in.

### Does it change anything on msi.com, or only read data?

It makes changes on msi.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/msi.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/msi.com/remove_from_cart
