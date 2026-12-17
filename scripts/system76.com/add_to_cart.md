# Add System76 product to cart

Automatically add System76 product to cart on system76.com. Put one product of the System76 US store in the cart, without signing in: the product of a page URL (as search-products and get-product return it), with its options (by name and value, as get-product lists them) and a quantity. Returns the cart line the store created (line id, product id, name, SKU, variant id, quantity, unit price, price before discount) and the value of the items added. Fails with a UserError when an option or value does not exist on the page, when the store refuses the add (for example a quantity above its stock), or when the URL is not a product page (laptop and desktop configurators are not supported). The cart lives in the browser's cookies, so the cart scripts must run in the same browser to see it.

- Site: system76.com
- Address: `reduck/system76.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/system76.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/system76.com/add_to_cart
```

## Input

- `url` (string, required): The product page on system76.com (the url of a search-products item).
- `options` (object, optional): Option name to value, as get-product lists them, e.g. {"Switch Sets": "Launch (90 Switches)"}. Omitted options keep the page's selection.
- `quantity` (integer, optional)

## Output

- `name` (string, required)
- `price` (number | null, required): The price the cart charges for one unit.
- `line_id` (string, required)
- `currency` (string, required)
- `quantity` (integer, required)
- `product_id` (string, required)
- `sku` (string | null, optional)
- `url` (string | null, optional)
- `value` (number | null, optional): The amount the store counts for the items added.
- `options` (object, optional): The options selected on the page when it was added.
- `list_price` (number | null, optional): The unit price before discount when the store gives one above the price.
- `variant_id` (string | null, optional)

## FAQ

### What does "Add System76 product to cart" do?

Put one product of the System76 US store in the cart, without signing in: the product of a page URL (as search-products and get-product return it), with its options (by name and value, as get-product lists them) and a quantity. Returns the cart line the store created (line id, product id, name, SKU, variant id, quantity, unit price, price before discount) and the value of the items added. Fails with a UserError when an option or value does not exist on the page, when the store refuses the add (for example a quantity above its stock), or when the URL is not a product page (laptop and desktop configurators are not supported). The cart lives in the browser's cookies, so the cart scripts must run in the same browser to see it.

### How do I automatically add System76 product to cart on system76.com?

Ask an AI agent connected to Reduck to run reduck/system76.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/add_to_cart

### Is there a system76.com API to add System76 product to cart?

You do not need one. "Add System76 product to cart" drives the real system76.com pages in a browser, so it works whether or not system76.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: options, quantity.

### What does it return?

It returns sku, url, name, price, value, line_id, options, currency, quantity, list_price, product_id, variant_id.

### Do I need to be logged in to system76.com?

No. It only uses pages of system76.com that are reachable without signing in.

### Does it change anything on system76.com, or only read data?

It makes changes on system76.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/system76.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/system76.com/add_to_cart
