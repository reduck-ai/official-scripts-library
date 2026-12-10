# List the Crutchfield cart items

Automatically list the Crutchfield cart items on crutchfield.com. List the items in the Crutchfield.com cart of this browser (signed out works): for each line, its cart line id, item number, title, subtitle, link, picture, quantity, line price and price before a reduction (numbers and as the page writes them), the savings label and the unit price when the line holds several; plus the cart's subtotal and estimated total. An empty cart gives an empty list.

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines, in the page's order.
- `total` (number | null, optional): Estimated total in US dollars.
- `currency` (string, optional): USD.
- `subtotal` (number | null, optional): Subtotal in US dollars.

## FAQ

### What does "List the Crutchfield cart items" do?

List the items in the Crutchfield.com cart of this browser (signed out works): for each line, its cart line id, item number, title, subtitle, link, picture, quantity, line price and price before a reduction (numbers and as the page writes them), the savings label and the unit price when the line holds several; plus the cart's subtotal and estimated total. An empty cart gives an empty list.

### How do I automatically list the Crutchfield cart items on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/list_cart_items

### Is there a crutchfield.com API to list the Crutchfield cart items?

You do not need one. "List the Crutchfield cart items" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, subtotal.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It only reads. It looks things up on crutchfield.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/list_cart_items
