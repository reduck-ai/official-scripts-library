# List CVS cart items

Automatically list CVS cart items on cvs.com. List the items in this browser's CVS cart, with prices, quantities and the estimated total.

- Site: cvs.com
- Address: `reduck/cvs.com/list_cart_items`
- Updated: 2026-11-30 (v1)
- Author: Reduck AI (reduck)

## About

Each line has its product id, name, quantity, unit price and line price in US dollars. The total includes the deals the site applies. The site sets the cart to store pickup. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cvs.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cvs.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): The number of items in the cart, all quantities added.
- `lines` (array, required)
- `total` (number | null, required): The estimated cart total in US dollars, after deals and before taxes.

## FAQ

### What does "List CVS cart items" do?

List the shopping items in the CVS (cvs.com, US) cart of this browser, as a guest: each line with its line id, product id, item id, name, quantity, unit price and line price in US dollars, plus the item count and the estimated total after the deals the site applies. The site sets the cart to store pickup at the store it picks for the browser's location. An empty cart gives count 0 and no lines. Nothing is paid or ordered.

### How do I automatically list CVS cart items on cvs.com?

Ask an AI agent connected to Reduck to run reduck/cvs.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/list_cart_items

### Is there a cvs.com API to list CVS cart items?

You do not need one. "List CVS cart items" drives the real cvs.com pages in a browser, so it works whether or not cvs.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to cvs.com?

No. It only uses pages of cvs.com that are reachable without signing in.

### Does it change anything on cvs.com, or only read data?

It only reads. It looks things up on cvs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cvs.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cvs.com/list_cart_items
