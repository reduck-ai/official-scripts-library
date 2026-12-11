# Remove item from JBL US cart

Automatically remove item from JBL US cart on jbl.com. Remove one line from the cart of the browser on JBL's US store (www.jbl.com), without signing in: the line of a variant SKU (e.g. JBLT530BTWHTAM) or of a line id, as add_to_cart and list_cart_items return them, through the cart page's remove button and its confirm dialog. Returns the store's message and the cart after the removal (its lines, item count and subtotal). A SKU or line id the cart does not hold fails with a user error. The cart lives in the browser that filled it: run it in the same browser as add_to_cart. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

- Site: jbl.com
- Address: `reduck/jbl.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbl.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbl.com/remove_from_cart
```

## Input

- `line_id` (string, optional): The store's id of the cart line (line_id from add_to_cart or list_cart_items).
- `variant_id` (string, optional): SKU of the cart line to remove, e.g. JBLT530BTWHTAM.

## Output

- `items` (array, required): The cart lines after the removal.
- `message` (string | null, required): The store's message, when it gives one.
- `subtotal` (number | null, required): In USD.
- `cart_count` (integer | null, required): Items left in the cart.
- `subtotal_text` (string | null, required)
- `removed_line_id` (string | null, required)
- `removed_variant_id` (string | null, required): SKU of the line the store removed.

## FAQ

### What does "Remove item from JBL US cart" do?

Remove one line from the cart of the browser on JBL's US store (www.jbl.com), without signing in: the line of a variant SKU (e.g. JBLT530BTWHTAM) or of a line id, as add_to_cart and list_cart_items return them, through the cart page's remove button and its confirm dialog. Returns the store's message and the cart after the removal (its lines, item count and subtotal). A SKU or line id the cart does not hold fails with a user error. The cart lives in the browser that filled it: run it in the same browser as add_to_cart. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

### How do I automatically remove item from JBL US cart on jbl.com?

Ask an AI agent connected to Reduck to run reduck/jbl.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/remove_from_cart

### Is there a jbl.com API to remove item from JBL US cart?

You do not need one. "Remove item from JBL US cart" drives the real jbl.com pages in a browser, so it works whether or not jbl.com offers an API for this.

### What information do I need to provide?

Optional: line_id, variant_id.

### What does it return?

It returns items, message, subtotal, cart_count, subtotal_text, removed_line_id, removed_variant_id.

### Do I need to be logged in to jbl.com?

No. It only uses pages of jbl.com that are reachable without signing in.

### Does it change anything on jbl.com, or only read data?

It makes changes on jbl.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbl.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbl.com/remove_from_cart
