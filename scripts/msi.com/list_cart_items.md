# List the cart of the MSI US store

Automatically list the cart of the MSI US store on msi.com. List the items in the cart of this browser in the MSI US official store (us-store.msi.com, the shop of msi.com in the United States), signed out: each line's cart id (which remove_from_cart takes), product id, title, URL, image, quantity, price and regular price with the text the cart shows, the options chosen and the product condition, and the line total; plus the totals the cart shows (sub-total, total…). An empty cart returns items empty.

- Site: msi.com
- Address: `reduck/msi.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/msi.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/msi.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `totals` (array, optional)
- `currency` (string | null, optional)

## FAQ

### What does "List the cart of the MSI US store" do?

List the items in the cart of this browser in the MSI US official store (us-store.msi.com, the shop of msi.com in the United States), signed out: each line's cart id (which remove_from_cart takes), product id, title, URL, image, quantity, price and regular price with the text the cart shows, the options chosen and the product condition, and the line total; plus the totals the cart shows (sub-total, total…). An empty cart returns items empty.

### How do I automatically list the cart of the MSI US store on msi.com?

Ask an AI agent connected to Reduck to run reduck/msi.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/list_cart_items

### Is there a msi.com API to list the cart of the MSI US store?

You do not need one. "List the cart of the MSI US store" drives the real msi.com pages in a browser, so it works whether or not msi.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, totals, currency.

### Do I need to be logged in to msi.com?

No. It only uses pages of msi.com that are reachable without signing in.

### Does it change anything on msi.com, or only read data?

It only reads. It looks things up on msi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/msi.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/msi.com/list_cart_items
