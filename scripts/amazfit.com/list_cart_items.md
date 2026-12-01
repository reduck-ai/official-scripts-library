# List Amazfit cart items

Automatically list Amazfit cart items on amazfit.com. List the items in the Amazfit US (us.amazfit.com) shopping cart of this browser: for each line its line id, product and variant ids, handle, name, variant, SKU, quantity, unit price, line price and struck-through price in US dollars, link, image and a review_hash (pass it to Remove from Amazfit cart), plus the item count and subtotal. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

- Site: amazfit.com
- Address: `reduck/amazfit.com/list_cart_items`
- Updated: 2026-11-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazfit.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazfit.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)

## FAQ

### What does "List Amazfit cart items" do?

List the items in the Amazfit US (us.amazfit.com) shopping cart of this browser: for each line its line id, product and variant ids, handle, name, variant, SKU, quantity, unit price, line price and struck-through price in US dollars, link, image and a review_hash (pass it to Remove from Amazfit cart), plus the item count and subtotal. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list Amazfit cart items on amazfit.com?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/list_cart_items

### Is there a amazfit.com API to list Amazfit cart items?

You do not need one. "List Amazfit cart items" drives the real amazfit.com pages in a browser, so it works whether or not amazfit.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to amazfit.com?

No. It only uses pages of amazfit.com that are reachable without signing in.

### Does it change anything on amazfit.com, or only read data?

It only reads. It looks things up on amazfit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazfit.com/list_cart_items
