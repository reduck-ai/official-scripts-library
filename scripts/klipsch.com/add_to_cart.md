# Add Klipsch product to cart

Automatically add Klipsch product to cart on klipsch.com. Put one product of Klipsch.com's US store in the cart of the browser (no sign-in needed), from its URL or id (from get-product or list_deals), in a finish of the page when it offers several. The product page adds one unit per add. Returns the cart line of the item added (its SKU, name, quantity, unit price in USD) and every line of the cart with the total number of units. A product or finish the store does not sell online fails with a user error that gives the site's reason. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

- Site: klipsch.com
- Address: `reduck/klipsch.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/klipsch.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/klipsch.com/add_to_cart
```

## Input

- `id` (string, optional): The part of the product URL after /products/ (the id of get-product). Give url or id.
- `url` (string, optional): The product's page, for example https://www.klipsch.com/products/r-51m-bookshelf-speaker. Give url or id.
- `finish` (string, optional): One of the finishes get-product returns for the product, for example Walnut. Omit to add the finish the page selects.

## Output

- `id` (string, required)
- `sku` (string, required): The part number the page sent to the cart.
- `url` (string, required)
- `cart` (array, required): Every line of the cart after the add.
- `line` (object | null, required): The cart line of the item added; null if the cart does not show it.
- `cart_count` (number, required)
- `finish` (string | null, optional): The finish added; null when the page offers no finish.
- `currency` (string, optional)

## FAQ

### What does "Add Klipsch product to cart" do?

Put one product of Klipsch.com's US store in the cart of the browser (no sign-in needed), from its URL or id (from get-product or list_deals), in a finish of the page when it offers several. The product page adds one unit per add. Returns the cart line of the item added (its SKU, name, quantity, unit price in USD) and every line of the cart with the total number of units. A product or finish the store does not sell online fails with a user error that gives the site's reason. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

### How do I automatically add Klipsch product to cart on klipsch.com?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/add_to_cart

### Is there a klipsch.com API to add Klipsch product to cart?

You do not need one. "Add Klipsch product to cart" drives the real klipsch.com pages in a browser, so it works whether or not klipsch.com offers an API for this.

### What information do I need to provide?

Optional: id, url, finish.

### What does it return?

It returns id, sku, url, cart, line, finish, currency, cart_count.

### Do I need to be logged in to klipsch.com?

No. It only uses pages of klipsch.com that are reachable without signing in.

### Does it change anything on klipsch.com, or only read data?

It makes changes on klipsch.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/klipsch.com/add_to_cart
