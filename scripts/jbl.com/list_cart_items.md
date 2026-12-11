# List JBL US cart items

Automatically list JBL US cart items on jbl.com. List the items in the cart of the browser on JBL's US store (www.jbl.com), without signing in, as the cart page shows them: SKU, name, URL, attributes (color, brand), quantity, unit price and price before the discount in USD, deal label, line total and picture, with the cart subtotal and item count. An empty cart returns no items. The cart lives in the browser that filled it: run it in the same browser as add_to_cart. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

- Site: jbl.com
- Address: `reduck/jbl.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbl.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbl.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer | null, required): Number of items the cart counts; 0 when empty.
- `items` (array, required): The cart lines, in page order. Empty when the cart is empty.
- `currency` (string, required): USD.
- `subtotal` (number | null, required): In USD; null when the cart is empty.
- `subtotal_text` (string | null, required)

## FAQ

### What does "List JBL US cart items" do?

List the items in the cart of the browser on JBL's US store (www.jbl.com), without signing in, as the cart page shows them: SKU, name, URL, attributes (color, brand), quantity, unit price and price before the discount in USD, deal label, line total and picture, with the cart subtotal and item count. An empty cart returns no items. The cart lives in the browser that filled it: run it in the same browser as add_to_cart. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

### How do I automatically list JBL US cart items on jbl.com?

Ask an AI agent connected to Reduck to run reduck/jbl.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/list_cart_items

### Is there a jbl.com API to list JBL US cart items?

You do not need one. "List JBL US cart items" drives the real jbl.com pages in a browser, so it works whether or not jbl.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal, subtotal_text.

### Do I need to be logged in to jbl.com?

No. It only uses pages of jbl.com that are reachable without signing in.

### Does it change anything on jbl.com, or only read data?

It only reads. It looks things up on jbl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbl.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbl.com/list_cart_items
