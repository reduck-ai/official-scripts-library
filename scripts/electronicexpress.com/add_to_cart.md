# Add Electronic Express product to cart

Automatically add Electronic Express product to cart on electronicexpress.com. Add a product to the Electronic Express shopping cart of this browser (no sign-in needed), by its catalog id or URL, with a quantity. To pick an option such as a color, pass the catalog id of that choice (get-product lists them in options). Returns the product's cart line after the add (quantity, price, options) and the cart's item count and subtotal. A product the page cannot sell (no add-to-cart button) and a quantity above the site's per-customer limit are refused with the site's reason.

- Site: electronicexpress.com
- Address: `reduck/electronicexpress.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronicexpress.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/add_to_cart
```

## Input

- `id` (string, optional): The number after /catalog/ in a product URL, as search-products returns it, or the catalog id of one option choice from get-product. Use it or url.
- `url` (string, optional): The product's electronicexpress.com URL (/catalog/<id>/...). Use it or id.
- `quantity` (integer, optional): How many to add. The site limits how many of one product a customer can have in the cart (often 5).

## Output

- `id` (string, required)
- `line` (object, required): The product's line in the cart after the add.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer | null, optional)
- `subtotal_text` (string | null, optional)

## FAQ

### What does "Add Electronic Express product to cart" do?

Add a product to the Electronic Express shopping cart of this browser (no sign-in needed), by its catalog id or URL, with a quantity. To pick an option such as a color, pass the catalog id of that choice (get-product lists them in options). Returns the product's cart line after the add (quantity, price, options) and the cart's item count and subtotal. A product the page cannot sell (no add-to-cart button) and a quantity above the site's per-customer limit are refused with the site's reason.

### How do I automatically add Electronic Express product to cart on electronicexpress.com?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/add_to_cart

### Is there a electronicexpress.com API to add Electronic Express product to cart?

You do not need one. "Add Electronic Express product to cart" drives the real electronicexpress.com pages in a browser, so it works whether or not electronicexpress.com offers an API for this.

### What information do I need to provide?

Optional: id, url, quantity.

### What does it return?

It returns id, line, currency, subtotal, cart_count, subtotal_text.

### Do I need to be logged in to electronicexpress.com?

No. It only uses pages of electronicexpress.com that are reachable without signing in.

### Does it change anything on electronicexpress.com, or only read data?

It makes changes on electronicexpress.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronicexpress.com/add_to_cart
