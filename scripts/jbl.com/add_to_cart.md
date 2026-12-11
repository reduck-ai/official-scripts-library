# Add JBL US product to cart

Automatically add JBL US product to cart on jbl.com. Put one product of JBL's US store (www.jbl.com) in the cart of the browser, without signing in: from its URL or its variant SKU (e.g. JBLT530BTWHTAM; pick the color with the variant_id that get-product lists), with a quantity. Returns the store's message, the cart line of the product after the add (SKU, name, quantity, unit price, color), the number of items in the cart and its subtotal. A product the store does not offer to order (sold out), or a quantity it refuses, fails with a user error that gives the store's words. The cart lives in that browser only. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

- Site: jbl.com
- Address: `reduck/jbl.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbl.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbl.com/add_to_cart
```

## Input

- `id` (string, optional): Variant SKU to add (e.g. JBLT530BTWHTAM), or a product id (e.g. TUNE530BT) for its default color.
- `url` (string, optional): Product page on www.jbl.com; its selected color is added.
- `quantity` (integer, optional): How many to add.

## Output

- `line` (object | null, required): The product's line in the cart after the add; null if the cart does not list it.
- `name` (string | null, required): Product name on its page.
- `message` (string | null, required): The store's message, e.g. "Item added to cart".
- `subtotal` (number | null, required): Cart subtotal in USD.
- `requested` (string, required): The url or id passed in.
- `cart_count` (integer | null, required): Number of items in the cart.
- `variant_id` (string | null, required): SKU the page added.
- `subtotal_text` (string | null, required)

## FAQ

### What does "Add JBL US product to cart" do?

Put one product of JBL's US store (www.jbl.com) in the cart of the browser, without signing in: from its URL or its variant SKU (e.g. JBLT530BTWHTAM; pick the color with the variant_id that get-product lists), with a quantity. Returns the store's message, the cart line of the product after the add (SKU, name, quantity, unit price, color), the number of items in the cart and its subtotal. A product the store does not offer to order (sold out), or a quantity it refuses, fails with a user error that gives the store's words. The cart lives in that browser only. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

### How do I automatically add JBL US product to cart on jbl.com?

Ask an AI agent connected to Reduck to run reduck/jbl.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/add_to_cart

### Is there a jbl.com API to add JBL US product to cart?

You do not need one. "Add JBL US product to cart" drives the real jbl.com pages in a browser, so it works whether or not jbl.com offers an API for this.

### What information do I need to provide?

Optional: id, url, quantity.

### What does it return?

It returns line, name, message, subtotal, requested, cart_count, variant_id, subtotal_text.

### Do I need to be logged in to jbl.com?

No. It only uses pages of jbl.com that are reachable without signing in.

### Does it change anything on jbl.com, or only read data?

It makes changes on jbl.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbl.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbl.com/add_to_cart
