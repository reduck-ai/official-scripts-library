# Add to LG US cart

Automatically add to LG US cart on lg.com. Put one product of the LG US store (lg.com/us) in the cart of the browser, with a quantity, from its product page URL (a variant, such as a color, has its own URL: get-product lists them). Works without signing in, on the browser's own cart. Returns the product added and the cart as the store then holds it: its id, its lines (product id, name, quantity, price) and its subtotal.

- Site: lg.com
- Address: `reduck/lg.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lg.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lg.com/add_to_cart
```

## Input

- `url` (string, required): URL of the product page on www.lg.com/us, as search-products or get-product return it.
- `quantity` (integer, optional): How many to add.

## Output

- `cart` (object, required)
- `added` (object, required)

## FAQ

### What does "Add to LG US cart" do?

Put one product of the LG US store (lg.com/us) in the cart of the browser, with a quantity, from its product page URL (a variant, such as a color, has its own URL: get-product lists them). Works without signing in, on the browser's own cart. Returns the product added and the cart as the store then holds it: its id, its lines (product id, name, quantity, price) and its subtotal.

### How do I automatically add to LG US cart on lg.com?

Ask an AI agent connected to Reduck to run reduck/lg.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/add_to_cart

### Is there a lg.com API to add to LG US cart?

You do not need one. "Add to LG US cart" drives the real lg.com pages in a browser, so it works whether or not lg.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns cart, added.

### Do I need to be logged in to lg.com?

No. It only uses pages of lg.com that are reachable without signing in.

### Does it change anything on lg.com, or only read data?

It makes changes on lg.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lg.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lg.com/add_to_cart
