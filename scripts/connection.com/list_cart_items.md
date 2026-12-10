# List Connection.com cart items

Automatically list Connection.com cart items on connection.com. List the items in the Connection.com cart of this browser (no sign-in needed): each line's SKU (Item #), name, product URL, quantity, unit price, line total and availability, plus the number of lines, the Product Subtotal and the site's message above the cart. An empty cart returns an empty items list.

- Site: connection.com
- Address: `reduck/connection.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/connection.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/connection.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines in page order.
- `message` (string | null, required): The site's message above the cart, when it shows one.
- `currency` (string, required): ISO currency code, USD.
- `subtotal` (string | null, required): Product Subtotal of the Order Summary, as the page writes it; null for an empty cart (no summary).
- `cart_count` (integer, required): Number of lines in the cart.

## FAQ

### What does "List Connection.com cart items" do?

List the items in the Connection.com cart of this browser (no sign-in needed): each line's SKU (Item #), name, product URL, quantity, unit price, line total and availability, plus the number of lines, the Product Subtotal and the site's message above the cart. An empty cart returns an empty items list.

### How do I automatically list Connection.com cart items on connection.com?

Ask an AI agent connected to Reduck to run reduck/connection.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/list_cart_items

### Is there a connection.com API to list Connection.com cart items?

You do not need one. "List Connection.com cart items" drives the real connection.com pages in a browser, so it works whether or not connection.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, message, currency, subtotal, cart_count.

### Do I need to be logged in to connection.com?

No. It only uses pages of connection.com that are reachable without signing in.

### Does it change anything on connection.com, or only read data?

It only reads. It looks things up on connection.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/connection.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/connection.com/list_cart_items
