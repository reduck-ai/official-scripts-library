# List the Mint Mobile cart

Automatically list the Mint Mobile cart on mintmobile.com. List what the cart of this browser holds on mintmobile.com, no sign-in needed: each line (a device and the plan bundled with it, or a plan alone) with its sku, name, kind (device or plan), bundle, price, price before a reduction, quantity and line total, and the subtotal and the number of bundles. An empty cart returns items empty. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as add_to_cart: a cart belongs to one browser.

- Site: mintmobile.com
- Address: `reduck/mintmobile.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mintmobile.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `subtotal` (number | null, required)
- `url` (string, optional)
- `count` (integer | null, optional)
- `currency` (string, optional)

## FAQ

### What does "List the Mint Mobile cart" do?

List what the cart of this browser holds on mintmobile.com, no sign-in needed: each line (a device and the plan bundled with it, or a plan alone) with its sku, name, kind (device or plan), bundle, price, price before a reduction, quantity and line total, and the subtotal and the number of bundles. An empty cart returns items empty. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as add_to_cart: a cart belongs to one browser.

### How do I automatically list the Mint Mobile cart on mintmobile.com?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/list_cart_items

### Is there a mintmobile.com API to list the Mint Mobile cart?

You do not need one. "List the Mint Mobile cart" drives the real mintmobile.com pages in a browser, so it works whether or not mintmobile.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, count, items, currency, subtotal.

### Do I need to be logged in to mintmobile.com?

No. It only uses pages of mintmobile.com that are reachable without signing in.

### Does it change anything on mintmobile.com, or only read data?

It only reads. It looks things up on mintmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mintmobile.com/list_cart_items
