# Add Jabra US product to cart

Automatically add Jabra US product to cart on jabra.com. Put a product of Jabra's US store (www.jabra.com) in the browser's guest cart, from its product or buy page URL (as Get Jabra US product, Search Jabra US products and List Jabra US deals return it), with the SKU of the version to add (from Get Jabra US product; the page's default version when omitted) and a quantity. No sign-in is needed. Returns the version's cart line after the add (SKU, name, quantity, unit price, the line total before and after its discounts, and the discounts) and the cart's item count, subtotal and total in US dollars. A SKU the product does not have, or a quantity the store refuses, fails with a user error. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: jabra.com
- Address: `reduck/jabra.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jabra.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jabra.com/add_to_cart
```

## Input

- `url` (string, required): The product page or its buy page, e.g. https://www.jabra.com/business/office-headsets/jabra-evolve/jabra-evolve2-30.
- `sku` (string, optional): The version to add, from Get Jabra US product variants, e.g. 23189-899-879-01. Omit for the page's default version.
- `quantity` (integer, optional): How many to add.

## Output

- `sku` (string, required)
- `url` (string, required)
- `line` (object | null, required): The version's cart line after the add.
- `added` (integer, optional)
- `total` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer, optional)

## FAQ

### What does "Add Jabra US product to cart" do?

Put a product of Jabra's US store (www.jabra.com) in the browser's guest cart, from its product or buy page URL (as Get Jabra US product, Search Jabra US products and List Jabra US deals return it), with the SKU of the version to add (from Get Jabra US product; the page's default version when omitted) and a quantity. No sign-in is needed. Returns the version's cart line after the add (SKU, name, quantity, unit price, the line total before and after its discounts, and the discounts) and the cart's item count, subtotal and total in US dollars. A SKU the product does not have, or a quantity the store refuses, fails with a user error. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically add Jabra US product to cart on jabra.com?

Ask an AI agent connected to Reduck to run reduck/jabra.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/add_to_cart

### Is there a jabra.com API to add Jabra US product to cart?

You do not need one. "Add Jabra US product to cart" drives the real jabra.com pages in a browser, so it works whether or not jabra.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: sku, quantity.

### What does it return?

It returns sku, url, line, added, total, currency, subtotal, cart_count.

### Do I need to be logged in to jabra.com?

No. It only uses pages of jabra.com that are reachable without signing in.

### Does it change anything on jabra.com, or only read data?

It makes changes on jabra.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jabra.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jabra.com/add_to_cart
