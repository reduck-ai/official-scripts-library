# Add Harman Kardon US product to cart

Automatically add Harman Kardon US product to cart on harmankardon.com. Put one product of Harman Kardon's US store (www.harmankardon.com) in the cart of the browser, without signing in: from its URL or its variant SKU (e.g. HKOS8BLKAM; pick the color with the variant_id that get-product lists), with a quantity. Returns the store's message, the cart line of the product after the add (SKU, name, quantity, unit price, color), the number of items in the cart and its subtotal. A product the store does not offer to order, or a quantity it refuses, fails with a user error that gives the store's words. The cart lives in that browser only. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

- Site: harmankardon.com
- Address: `reduck/harmankardon.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harmankardon.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/add_to_cart
```

## Input

- `id` (string, optional): Variant SKU to add (e.g. HKOS8BLKAM), or a product id for its default color.
- `url` (string, optional): Product page on www.harmankardon.com; its selected color is added.
- `quantity` (integer, optional): How many to add.

## Output

- `line` (object | null, required): The product's cart line after the add.
- `name` (string | null, required): Product name on its page.
- `message` (string | null, required): The store's message.
- `subtotal` (number | null, required): In USD.
- `requested` (string, required): The url or id passed in.
- `cart_count` (integer | null, required): Items in the cart.
- `variant_id` (string | null, required): SKU the page added.
- `subtotal_text` (string | null, required)

## FAQ

### What does "Add Harman Kardon US product to cart" do?

Put one product of Harman Kardon's US store (www.harmankardon.com) in the cart of the browser, without signing in: from its URL or its variant SKU (e.g. HKOS8BLKAM; pick the color with the variant_id that get-product lists), with a quantity. Returns the store's message, the cart line of the product after the add (SKU, name, quantity, unit price, color), the number of items in the cart and its subtotal. A product the store does not offer to order, or a quantity it refuses, fails with a user error that gives the store's words. The cart lives in that browser only. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

### How do I automatically add Harman Kardon US product to cart on harmankardon.com?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/add_to_cart

### Is there a harmankardon.com API to add Harman Kardon US product to cart?

You do not need one. "Add Harman Kardon US product to cart" drives the real harmankardon.com pages in a browser, so it works whether or not harmankardon.com offers an API for this.

### What information do I need to provide?

Optional: id, url, quantity.

### What does it return?

It returns line, name, message, subtotal, requested, cart_count, variant_id, subtotal_text.

### Do I need to be logged in to harmankardon.com?

No. It only uses pages of harmankardon.com that are reachable without signing in.

### Does it change anything on harmankardon.com, or only read data?

It makes changes on harmankardon.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harmankardon.com/add_to_cart
