# List the Shure USA cart

Automatically list the Shure USA cart on shure.com. List the items in the cart of the Shure US store (store.shure.com, the cart that add_to_cart fills), with no sign-in: each line's id, title with its options, product URL, quantity, line price and image. An empty cart returns no items.

- Site: shure.com
- Address: `reduck/shure.com/list_cart_items`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shure.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shure.com/list_cart_items
```

## Input

It takes no input.

## Output

- `url` (string, required): The cart page read.
- `count` (integer, required): The sum of the quantities of the lines.
- `items` (array, required): The lines of the cart, in the order of the page.
- `currency` (string, optional): ISO code, USD.

## FAQ

### What does "List the Shure USA cart" do?

List the items in the cart of the Shure US store (store.shure.com, the cart that add_to_cart fills), with no sign-in: each line's id, title with its options, product URL, quantity, line price and image. An empty cart returns no items.

### How do I automatically list the Shure USA cart on shure.com?

Ask an AI agent connected to Reduck to run reduck/shure.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/list_cart_items

### Is there a shure.com API to list the Shure USA cart?

You do not need one. "List the Shure USA cart" drives the real shure.com pages in a browser, so it works whether or not shure.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, count, items, currency.

### Do I need to be logged in to shure.com?

No. It only uses pages of shure.com that are reachable without signing in.

### Does it change anything on shure.com, or only read data?

It only reads. It looks things up on shure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shure.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shure.com/list_cart_items
