# Add to Bose US cart

Automatically add to Bose US cart on bose.com. Put one product of Bose's US store (bose.com) in the cart of the browser (no sign-in needed), from its URL or product id, in a color and a quantity. Returns the variant added, the quantity asked, the store's message, and the number of items in the cart with each cart line.

- Site: bose.com
- Address: `reduck/bose.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/add_to_cart
```

## Input

- `url` (string, optional): Product page on www.bose.com, as search-products or get-product return it (it can carry a color).
- `color` (string, optional): Color to add, as get-product lists it in options, e.g. "Black". Default: the color the page shows.
- `quantity` (integer, optional): Quantity to add. The product page adds one; for more, the script raises the line with the + of the cart (Bose allows up to 9 per line).
- `product_id` (string, optional): Bose product id, e.g. SLMC2-SPEAKERWIRELESS. Give url or product_id.

## Output

- `added` (boolean, required): True when the store answered that the product went into the cart.
- `lines` (array, required)
- `message` (string | null, required): The store's answer, e.g. "Product Added to Cart".
- `quantity` (integer, required): Quantity sent.
- `cart_count` (integer | null, required): Total quantity in the cart after the add.
- `variant_id` (string | null, required): The variant sent to the cart.

## FAQ

### What does "Add to Bose US cart" do?

Put one product of Bose's US store (bose.com) in the cart of the browser (no sign-in needed), from its URL or product id, in a color and a quantity. Returns the variant added, the quantity asked, the store's message, and the number of items in the cart with each cart line.

### How do I automatically add to Bose US cart on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/add_to_cart

### Is there a bose.com API to add to Bose US cart?

You do not need one. "Add to Bose US cart" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Optional: url, color, quantity, product_id.

### What does it return?

It returns added, lines, message, quantity, cart_count, variant_id.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It makes changes on bose.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/add_to_cart
