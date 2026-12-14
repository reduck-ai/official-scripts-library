# Add Sceptre product to cart

Automatically add Sceptre product to cart on sceptre.com. Put one product of the Sceptre US store in the browser's cart, which needs no sign-in, from its product id or URL, with a quantity. Only products whose page offers Add to Cart can be added (mostly accessories such as remotes, cables and stands); a product sold only through other retailers, out of stock or waiting for restock is refused with the label its page shows. Returns the store's confirmation, the product's cart line after the add (quantity, unit price, line total) and the cart's item count and subtotal.

- Site: sceptre.com
- Address: `reduck/sceptre.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sceptre.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sceptre.com/add_to_cart
```

## Input

- `product` (string, required): The product id (for example 1469, as search-products and get-product return it) or the URL of the product page on sceptre.com.
- `quantity` (integer, optional): How many to add.

## Output

- `line` (object | null, required): The product's line in the cart after the add. Null if the cart does not show it.
- `message` (string, required): The store's confirmation, as it writes it.
- `currency` (string, required)
- `subtotal` (number | null, required): The cart's Sub-Total, in US dollars.
- `item_count` (integer, required): The item count the cart link of the store shows.
- `product_id` (string, required)
- `quantity_added` (integer, required)

## FAQ

### What does "Add Sceptre product to cart" do?

Put one product of the Sceptre US store in the browser's cart, which needs no sign-in, from its product id or URL, with a quantity. Only products whose page offers Add to Cart can be added (mostly accessories such as remotes, cables and stands); a product sold only through other retailers, out of stock or waiting for restock is refused with the label its page shows. Returns the store's confirmation, the product's cart line after the add (quantity, unit price, line total) and the cart's item count and subtotal.

### How do I automatically add Sceptre product to cart on sceptre.com?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/add_to_cart

### Is there a sceptre.com API to add Sceptre product to cart?

You do not need one. "Add Sceptre product to cart" drives the real sceptre.com pages in a browser, so it works whether or not sceptre.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns line, message, currency, subtotal, item_count, product_id, quantity_added.

### Do I need to be logged in to sceptre.com?

No. It only uses pages of sceptre.com that are reachable without signing in.

### Does it change anything on sceptre.com, or only read data?

It makes changes on sceptre.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sceptre.com/add_to_cart
