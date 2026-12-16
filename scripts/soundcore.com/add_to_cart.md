# Add soundcore US product to cart

Automatically add soundcore US product to cart on soundcore.com. Add a product of the soundcore US store (soundcore.com) to the cart of the browser, with no sign-in: from its URL or its handle, optionally one variant of it (for example a color), and a quantity. Without a variant, the store adds the variant its page selects, the first one in stock. Returns the cart line of the variant after the add (quantity before and after, unit price, line total after the store's automatic discount, discount codes, options, SKU, image) and the cart's item count and subtotal. A sold-out variant, or a variant the product does not have, fails with a clear error. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

- Site: soundcore.com
- Address: `reduck/soundcore.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/soundcore.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/soundcore.com/add_to_cart
```

## Input

- `product` (string, required): The product's URL on soundcore.com (as search-products and get-product return it; a ?variant= in it selects that variant), or its handle, the last part of that URL (for example p40i-a3955011).
- `quantity` (integer, optional): How many to add.
- `variant_id` (string, optional): The variant to add, as get-product returns it in variants[].id. Omit to add the variant the page selects (the first one in stock).

## Output

- `line` (object, required): The cart line of the variant after the add.
- `added` (integer, required)
- `product` (string, required)
- `cart_count` (integer, required)
- `variant_id` (string, required): The variant added.
- `currency` (string | null, optional): For example USD.
- `subtotal` (number | null, optional): After the store's line discounts, before tax and shipping.

## FAQ

### What does "Add soundcore US product to cart" do?

Add a product of the soundcore US store (soundcore.com) to the cart of the browser, with no sign-in: from its URL or its handle, optionally one variant of it (for example a color), and a quantity. Without a variant, the store adds the variant its page selects, the first one in stock. Returns the cart line of the variant after the add (quantity before and after, unit price, line total after the store's automatic discount, discount codes, options, SKU, image) and the cart's item count and subtotal. A sold-out variant, or a variant the product does not have, fails with a clear error. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

### How do I automatically add soundcore US product to cart on soundcore.com?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/add_to_cart

### Is there a soundcore.com API to add soundcore US product to cart?

You do not need one. "Add soundcore US product to cart" drives the real soundcore.com pages in a browser, so it works whether or not soundcore.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity, variant_id.

### What does it return?

It returns line, added, product, currency, subtotal, cart_count, variant_id.

### Do I need to be logged in to soundcore.com?

No. It only uses pages of soundcore.com that are reachable without signing in.

### Does it change anything on soundcore.com, or only read data?

It makes changes on soundcore.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/soundcore.com/add_to_cart
