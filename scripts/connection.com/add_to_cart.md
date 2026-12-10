# Add Connection.com product to cart

Automatically add Connection.com product to cart on connection.com. Add a product to the Connection.com cart of this browser (no sign-in needed) by SKU (Item #) or product URL, with a quantity. Returns the product's cart line after the add (name, quantity, unit price, line total, availability), the number of lines in the cart, the Product Subtotal and the site's confirmation message. Adding a product already in the cart raises its quantity.

- Site: connection.com
- Address: `reduck/connection.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/connection.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/connection.com/add_to_cart
```

## Input

- `sku` (string, optional): Connection item number, e.g. 12762408 (search-products items[].sku, get-product sku).
- `url` (string, optional): A connection.com product URL (/product/<name>/<part>/<sku>). Give sku or url.
- `quantity` (integer, optional): How many to add.

## Output

- `sku` (string, required): The SKU added.
- `line` (object | null, required): The product's cart line after the add; null if the cart does not show it.
- `message` (string | null, required): The site's message above the cart, e.g. The following item has been added: 12762408.
- `subtotal` (string | null, required): Product Subtotal of the Order Summary, as the page writes it.
- `cart_count` (integer, required): Number of lines in the cart.
- `currency` (string, optional): ISO currency code, USD.

## FAQ

### What does "Add Connection.com product to cart" do?

Add a product to the Connection.com cart of this browser (no sign-in needed) by SKU (Item #) or product URL, with a quantity. Returns the product's cart line after the add (name, quantity, unit price, line total, availability), the number of lines in the cart, the Product Subtotal and the site's confirmation message. Adding a product already in the cart raises its quantity.

### How do I automatically add Connection.com product to cart on connection.com?

Ask an AI agent connected to Reduck to run reduck/connection.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/add_to_cart

### Is there a connection.com API to add Connection.com product to cart?

You do not need one. "Add Connection.com product to cart" drives the real connection.com pages in a browser, so it works whether or not connection.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, quantity.

### What does it return?

It returns sku, line, message, currency, subtotal, cart_count.

### Do I need to be logged in to connection.com?

No. It only uses pages of connection.com that are reachable without signing in.

### Does it change anything on connection.com, or only read data?

It makes changes on connection.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/connection.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/connection.com/add_to_cart
