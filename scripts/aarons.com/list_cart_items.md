# List Aaron's cart items

Automatically list Aaron's cart items on aarons.com. List the items in the Aaron's (rent-to-own) cart of the browser, with no sign-in: each item's SKU, title, brand, product URL, picture and cart line id, plus the item count the cart page states. Aaron's cart page shows no price and no quantity for its items (the lease payment is set at checkout), and the cart holds one lease at a time. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers; a new managed browser starts with an empty cart, so run it in the browser that added the item.

- Site: aarons.com
- Address: `reduck/aarons.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `item_count` (integer, required): Number of items the cart page states (0 when empty).

## FAQ

### What does "List Aaron's cart items" do?

List the items in the Aaron's (rent-to-own) cart of the browser, with no sign-in: each item's SKU, title, brand, product URL, picture and cart line id, plus the item count the cart page states. Aaron's cart page shows no price and no quantity for its items (the lease payment is set at checkout), and the cart holds one lease at a time. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers; a new managed browser starts with an empty cart, so run it in the browser that added the item.

### How do I automatically list Aaron's cart items on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/list_cart_items

### Is there a aarons.com API to list Aaron's cart items?

You do not need one. "List Aaron's cart items" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, item_count.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It only reads. It looks things up on aarons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/list_cart_items
