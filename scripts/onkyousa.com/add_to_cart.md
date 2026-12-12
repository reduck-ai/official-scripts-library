# Add Onkyo USA product to cart

Automatically add Onkyo USA product to cart on onkyousa.com. Put one unit of a product of the Onkyo US store (onkyo.com, formerly onkyousa.com) in the cart of the browser, with no sign-in. Takes the product page URL, as list_deals and get-product return it, and optionally the SKU of a finish (a variant sku of get-product); without a SKU it adds the finish the page selects first. Returns the cart line of the product after the add (its quantity grows by one when it was already in the cart) and every line of the cart, with price and quantity. The product page adds one unit at a time: call again to add one more. A finish that the store does not sell now (out of stock) fails. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

- Site: onkyousa.com
- Address: `reduck/onkyousa.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/onkyousa.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/add_to_cart
```

## Input

- `url` (string, required): The product page on onkyo.com, as list_deals and get-product return it (for example https://onkyo.com/home-audio/gx-30arc).
- `sku` (string, optional): The SKU of the finish to add, as get-product returns it in variants (for example GX30ARCWCUU). Omit it to add the finish the page selects first.

## Output

- `sku` (string, required): The SKU of the finish added.
- `url` (string, required): The product page used.
- `line` (object | null, required): The cart line of the product after the add. Null when the cart the store sent back does not hold it.
- `cart_items` (array, required): Every line of the cart after the add.
- `cart_url` (string | null, optional): The cart page the product page links to after the add.

## FAQ

### What does "Add Onkyo USA product to cart" do?

Put one unit of a product of the Onkyo US store (onkyo.com, formerly onkyousa.com) in the cart of the browser, with no sign-in. Takes the product page URL, as list_deals and get-product return it, and optionally the SKU of a finish (a variant sku of get-product); without a SKU it adds the finish the page selects first. Returns the cart line of the product after the add (its quantity grows by one when it was already in the cart) and every line of the cart, with price and quantity. The product page adds one unit at a time: call again to add one more. A finish that the store does not sell now (out of stock) fails. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

### How do I automatically add Onkyo USA product to cart on onkyousa.com?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/add_to_cart

### Is there a onkyousa.com API to add Onkyo USA product to cart?

You do not need one. "Add Onkyo USA product to cart" drives the real onkyousa.com pages in a browser, so it works whether or not onkyousa.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: sku.

### What does it return?

It returns sku, url, line, cart_url, cart_items.

### Do I need to be logged in to onkyousa.com?

No. It only uses pages of onkyousa.com that are reachable without signing in.

### Does it change anything on onkyousa.com, or only read data?

It makes changes on onkyousa.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/onkyousa.com/add_to_cart
