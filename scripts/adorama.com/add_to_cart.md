# Add an Adorama product to the cart

Automatically add an Adorama product to the cart on adorama.com. Put one Adorama.com product in the cart of this browser, from its product page link (one variant: the link of the color or kit wanted, as Get an Adorama product lists them), with a quantity. Works signed out. Returns what Adorama answers: the line added (SKU, title, price, quantity) and the cart's item count and subtotal after the add. A link that is not an Adorama product page fails with an error that says so.

- Site: adorama.com
- Address: `reduck/adorama.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adorama.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adorama.com/add_to_cart
```

## Input

- `url` (string, required): Link of the Adorama product page of the variant to add (its path ends with /p/<sku>).
- `quantity` (integer, optional): How many to add.

## Output

- `sku` (string, required): SKU added.
- `quantity` (integer, required): Quantity of this SKU in the cart after the add.
- `cart_count` (integer, required): Number of items in the cart after the add.
- `price` (number | null, optional): Unit price of the line in US dollars.
- `title` (string | null, optional): Title of the line in the cart.
- `currency` (string, optional): USD.
- `cart_subtotal` (number | null, optional): Cart subtotal in US dollars after the add.

## FAQ

### What does "Add an Adorama product to the cart" do?

Put one Adorama.com product in the cart of this browser, from its product page link (one variant: the link of the color or kit wanted, as Get an Adorama product lists them), with a quantity. Works signed out. Returns what Adorama answers: the line added (SKU, title, price, quantity) and the cart's item count and subtotal after the add. A link that is not an Adorama product page fails with an error that says so.

### How do I automatically add an Adorama product to the cart on adorama.com?

Ask an AI agent connected to Reduck to run reduck/adorama.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/add_to_cart

### Is there a adorama.com API to add an Adorama product to the cart?

You do not need one. "Add an Adorama product to the cart" drives the real adorama.com pages in a browser, so it works whether or not adorama.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns sku, price, title, currency, quantity, cart_count, cart_subtotal.

### Do I need to be logged in to adorama.com?

No. It only uses pages of adorama.com that are reachable without signing in.

### Does it change anything on adorama.com, or only read data?

It makes changes on adorama.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adorama.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adorama.com/add_to_cart
