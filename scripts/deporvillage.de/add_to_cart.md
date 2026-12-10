# Add deporvillage.de product to cart

Automatically add deporvillage.de product to cart on deporvillage.de. Put one deporvillage.de product in the guest cart, by its page URL, with its size and a quantity. Returns the cart line after the add (SKU, size, quantity, prices, delivery date) and the cart's item count and totals. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE"): a device keeps one guest cart across runs.

- Site: deporvillage.de
- Address: `reduck/deporvillage.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/add_to_cart
```

## Input

- `url` (string, required): The product page URL, e.g. https://www.deporvillage.de/skechers-uno-stand-on-air-damen-sneaker-weiss (the `url` of search-products or get-product).
- `size` (string, optional): The size to add, as the site names it (the `name` of a size in get-product), e.g. "38" or "M". Required when the product has sizes.
- `quantity` (integer, optional): How many to add.

## Output

- `sku` (string, required): The SKU of the variant that was added.
- `line` (object, required): The cart line of the product after the add.
- `cart_count` (integer, required): The number of items in the cart.
- `size` (string | null, optional): Null for a product with no size.
- `total` (number | null, optional): The total of the cart, without shipping.
- `currency` (string | null, optional): ISO 4217 code.
- `discount` (number | null, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "Add deporvillage.de product to cart" do?

Put one deporvillage.de product in the guest cart, by its page URL, with its size and a quantity. Returns the cart line after the add (SKU, size, quantity, prices, delivery date) and the cart's item count and totals. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE"): a device keeps one guest cart across runs.

### How do I automatically add deporvillage.de product to cart on deporvillage.de?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/add_to_cart

### Is there a deporvillage.de API to add deporvillage.de product to cart?

You do not need one. "Add deporvillage.de product to cart" drives the real deporvillage.de pages in a browser, so it works whether or not deporvillage.de offers an API for this.

### What information do I need to provide?

Required: url. Optional: size, quantity.

### What does it return?

It returns sku, line, size, total, currency, discount, subtotal, cart_count.

### Do I need to be logged in to deporvillage.de?

No. It only uses pages of deporvillage.de that are reachable without signing in.

### Does it change anything on deporvillage.de, or only read data?

It makes changes on deporvillage.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.de/add_to_cart
