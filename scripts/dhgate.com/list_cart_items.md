# List DHgate cart items

Automatically list DHgate cart items on dhgate.com. Read the DHgate cart of the browser (the guest cart when signed out): each line's cart line id, item code, title, product URL, picture, variant as the cart writes it, unit price and line subtotal (numbers and DHgate's labels), quantity, store, and the sku id when the cart gives it. An empty cart returns an empty list. Prices are in the currency the cart shows the browser, given as currency.

- Site: dhgate.com
- Address: `reduck/dhgate.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dhgate.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dhgate.com/list_cart_items
```

## Input

It takes no input.

## Output

- `url` (string, required)
- `items` (array, required)
- `currency` (string | null, required)

## FAQ

### What does "List DHgate cart items" do?

Read the DHgate cart of the browser (the guest cart when signed out): each line's cart line id, item code, title, product URL, picture, variant as the cart writes it, unit price and line subtotal (numbers and DHgate's labels), quantity, store, and the sku id when the cart gives it. An empty cart returns an empty list. Prices are in the currency the cart shows the browser, given as currency.

### How do I automatically list DHgate cart items on dhgate.com?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/list_cart_items

### Is there a dhgate.com API to list DHgate cart items?

You do not need one. "List DHgate cart items" drives the real dhgate.com pages in a browser, so it works whether or not dhgate.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, items, currency.

### Do I need to be logged in to dhgate.com?

No. It only uses pages of dhgate.com that are reachable without signing in.

### Does it change anything on dhgate.com, or only read data?

It only reads. It looks things up on dhgate.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dhgate.com/list_cart_items
