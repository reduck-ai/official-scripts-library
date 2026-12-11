# Remove item from Harman Kardon US cart

Automatically remove item from Harman Kardon US cart on harmankardon.com. Remove one line from the cart of the browser on Harman Kardon's US store (www.harmankardon.com), without signing in: the line of a variant SKU (e.g. HKOS8BLKAM) or of a line id, as add_to_cart and list_cart_items return them, through the cart page's remove button and its confirm dialog. Returns the store's message and the cart after the removal (its lines, item count and subtotal). A SKU or line id the cart does not hold fails with a user error. The cart lives in the browser that filled it: run it in the same browser as add_to_cart. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

- Site: harmankardon.com
- Address: `reduck/harmankardon.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harmankardon.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/remove_from_cart
```

## Input

- `line_id` (string, optional): The store's id of the cart line (line_id from add_to_cart or list_cart_items).
- `variant_id` (string, optional): SKU of the cart line to remove, e.g. HKOS8BLKAM.

## Output

- `items` (array, required): The cart lines after the removal.
- `message` (string | null, required): The store's message, when it gives one.
- `subtotal` (number | null, required): In USD; null when the cart is empty.
- `cart_count` (integer | null, required): Items left in the cart.
- `subtotal_text` (string | null, required)
- `removed_line_id` (string | null, required)
- `removed_variant_id` (string | null, required): SKU of the line the store removed.

## FAQ

### What does "Remove item from Harman Kardon US cart" do?

Remove one line from the cart of the browser on Harman Kardon's US store (www.harmankardon.com), without signing in: the line of a variant SKU (e.g. HKOS8BLKAM) or of a line id, as add_to_cart and list_cart_items return them, through the cart page's remove button and its confirm dialog. Returns the store's message and the cart after the removal (its lines, item count and subtotal). A SKU or line id the cart does not hold fails with a user error. The cart lives in the browser that filled it: run it in the same browser as add_to_cart. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

### How do I automatically remove item from Harman Kardon US cart on harmankardon.com?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/remove_from_cart

### Is there a harmankardon.com API to remove item from Harman Kardon US cart?

You do not need one. "Remove item from Harman Kardon US cart" drives the real harmankardon.com pages in a browser, so it works whether or not harmankardon.com offers an API for this.

### What information do I need to provide?

Optional: line_id, variant_id.

### What does it return?

It returns items, message, subtotal, cart_count, subtotal_text, removed_line_id, removed_variant_id.

### Do I need to be logged in to harmankardon.com?

No. It only uses pages of harmankardon.com that are reachable without signing in.

### Does it change anything on harmankardon.com, or only read data?

It makes changes on harmankardon.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harmankardon.com/remove_from_cart
