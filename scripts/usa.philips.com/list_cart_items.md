# List Philips US cart items

Automatically list Philips US cart items on usa.philips.com. List the items in this browser's cart on the Philips US store (usa.philips.com), as the store holds it: the number of units, the subtotal and total in US dollars, and each line with its line id, model number, name, picture, quantity, unit price and line price. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

- Site: usa.philips.com
- Address: `reduck/usa.philips.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/usa.philips.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `items` (array, required)
- `total` (number | null, optional): In USD, before checkout.
- `currency` (string, optional)
- `subtotal` (number | null, optional): In USD.

## FAQ

### What does "List Philips US cart items" do?

List the items in this browser's cart on the Philips US store (usa.philips.com), as the store holds it: the number of units, the subtotal and total in US dollars, and each line with its line id, model number, name, picture, quantity, unit price and line price. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

### How do I automatically list Philips US cart items on usa.philips.com?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/list_cart_items

### Is there a usa.philips.com API to list Philips US cart items?

You do not need one. "List Philips US cart items" drives the real usa.philips.com pages in a browser, so it works whether or not usa.philips.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, total, currency, subtotal.

### Do I need to be logged in to usa.philips.com?

No. It only uses pages of usa.philips.com that are reachable without signing in.

### Does it change anything on usa.philips.com, or only read data?

It only reads. It looks things up on usa.philips.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/usa.philips.com/list_cart_items
