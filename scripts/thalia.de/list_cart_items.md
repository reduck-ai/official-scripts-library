# List Thalia cart items

Automatically list Thalia cart items on thalia.de. List the items in the Thalia Germany (thalia.de) shopping cart of this browser, as the site holds it: for each line its line id, product id, offer id (always null), name, seller (always Thalia), quantity, unit price and line price in euros, plus the number of units and the value of the products before shipping. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

- Site: thalia.de
- Address: `reduck/thalia.de/list_cart_items`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thalia.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thalia.de/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of units in the cart.
- `lines` (array, required)
- `total` (number | null, required): Value of the products in the cart in euros, before shipping.

## FAQ

### What does "List Thalia cart items" do?

List the items in the Thalia Germany (thalia.de) shopping cart of this browser, as the site holds it: for each line its line id, product id, offer id (always null), name, seller (always Thalia), quantity, unit price and line price in euros, plus the number of units and the value of the products before shipping. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

### How do I automatically list Thalia cart items on thalia.de?

Ask an AI agent connected to Reduck to run reduck/thalia.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/list_cart_items

### Is there a thalia.de API to list Thalia cart items?

You do not need one. "List Thalia cart items" drives the real thalia.de pages in a browser, so it works whether or not thalia.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to thalia.de?

No. It only uses pages of thalia.de that are reachable without signing in.

### Does it change anything on thalia.de, or only read data?

It only reads. It looks things up on thalia.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thalia.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thalia.de/list_cart_items
