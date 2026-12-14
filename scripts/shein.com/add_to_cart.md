# Add SHEIN product to cart

Automatically add SHEIN product to cart on shein.com. Puts one SHEIN US (us.shein.com) product in the cart of the browser (no sign-in needed), from its URL or goods id, with its size and a quantity. Each colour of a SHEIN product is its own goods id: pass the id of the colour wanted. A product with sizes needs `size`, as the page labels it ("4 (S)") or its short form ("S", "4"); an unknown or sold-out size fails with the sizes the page offers. Returns the cart line SHEIN created or updated and the cart's item count.

- Site: shein.com
- Address: `reduck/shein.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shein.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shein.com/add_to_cart
```

## Input

- `product` (string, required): The product's URL on us.shein.com (…-p-<goods id>.html), or its goods id, e.g. '53730792'.
- `size` (string, optional): The size, as the product page labels it ('4 (S)') or its short form ('S' or '4'). Required when the product has sizes.
- `quantity` (integer, optional): How many to add. The product page adds one at a time: the script adds them one by one.

## Output

- `line` (object | null, required): The cart line after the last add, from SHEIN's answer.
- `added` (integer, required): How many SHEIN confirmed added in this run.
- `goods_id` (string, required): Goods id added.
- `size` (string | null, optional): Size chosen, as the page labels it; null for a product without sizes.
- `title` (string | null, optional): Product name, from the product page.
- `message` (string | null, optional): SHEIN's confirmation text, e.g. '1 items added Successfully!'.
- `cart_count` (integer | null, optional): Items in the whole cart after the add, from SHEIN's answer.

## FAQ

### What does "Add SHEIN product to cart" do?

Puts one SHEIN US (us.shein.com) product in the cart of the browser (no sign-in needed), from its URL or goods id, with its size and a quantity. Each colour of a SHEIN product is its own goods id: pass the id of the colour wanted. A product with sizes needs `size`, as the page labels it ("4 (S)") or its short form ("S", "4"); an unknown or sold-out size fails with the sizes the page offers. Returns the cart line SHEIN created or updated and the cart's item count.

### How do I automatically add SHEIN product to cart on shein.com?

Ask an AI agent connected to Reduck to run reduck/shein.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/add_to_cart

### Is there a shein.com API to add SHEIN product to cart?

You do not need one. "Add SHEIN product to cart" drives the real shein.com pages in a browser, so it works whether or not shein.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: size, quantity.

### What does it return?

It returns line, size, added, title, message, goods_id, cart_count.

### Do I need to be logged in to shein.com?

No. It only uses pages of shein.com that are reachable without signing in.

### Does it change anything on shein.com, or only read data?

It makes changes on shein.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shein.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shein.com/add_to_cart
