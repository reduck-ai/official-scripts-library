# List Provantage cart items

Automatically list Provantage cart items on provantage.com. List the items in the Provantage cart of the browser, which needs no sign-in: each line's SKU, name, product URL, picture, manufacturer part number, stock, unit price, price breakdown (for example an instant saving), notices such as a limit per customer, and quantity, plus the cart item count and subtotal. An empty cart returns an empty list.

- Site: provantage.com
- Address: `reduck/provantage.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/provantage.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/provantage.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines in page order; empty when the cart is empty.
- `currency` (string, optional): ISO currency code of the amounts, USD.
- `subtotal` (number | null, optional): Cart subtotal; null when the cart is empty.
- `cart_count` (integer | null, optional): Number of items in the cart, from the cart summary of the header (0 when empty).
- `cart_summary` (string | null, optional): The cart summary of the header as written, e.g. 2 Items = $202.14.
- `subtotal_text` (string | null, optional): Cart subtotal as written.

## FAQ

### What does "List Provantage cart items" do?

List the items in the Provantage cart of the browser, which needs no sign-in: each line's SKU, name, product URL, picture, manufacturer part number, stock, unit price, price breakdown (for example an instant saving), notices such as a limit per customer, and quantity, plus the cart item count and subtotal. An empty cart returns an empty list.

### How do I automatically list Provantage cart items on provantage.com?

Ask an AI agent connected to Reduck to run reduck/provantage.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/list_cart_items

### Is there a provantage.com API to list Provantage cart items?

You do not need one. "List Provantage cart items" drives the real provantage.com pages in a browser, so it works whether or not provantage.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, subtotal, cart_count, cart_summary, subtotal_text.

### Do I need to be logged in to provantage.com?

No. It only uses pages of provantage.com that are reachable without signing in.

### Does it change anything on provantage.com, or only read data?

It only reads. It looks things up on provantage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/provantage.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/provantage.com/list_cart_items
