# Add Sennheiser US product to cart

Automatically add Sennheiser US product to cart on sennheiser.com. Put a product of Sennheiser's US store (www.sennheiser.com, the pro audio store) in the browser's guest cart, by its product page URL (as Search Sennheiser US products and Get Sennheiser US product return it), with a quantity. A product with several versions (colors, connectors) has one page per version: pass the URL of the version to add. No sign-in is needed. Returns the product's cart line after the add (quantity, unit price and price before a discount in US dollars), and the cart's item count and subtotal. A product the store does not sell online, or a quantity above the store's limit for one line, fails with a user error and adds nothing.

- Site: sennheiser.com
- Address: `reduck/sennheiser.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sennheiser.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/add_to_cart
```

## Input

- `url` (string, required): The product page of the version to add, e.g. https://www.sennheiser.com/en-us/catalog/products/microphones/e-835/e-835-004513.
- `quantity` (integer, optional): How many to add to the line. The store allows a few per line (5 for most products).

## Output

- `url` (string, required)
- `line` (object | null, required): The product's cart line after the add.
- `article_number` (string, required)
- `added` (integer, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `tax_note` (string | null, optional)
- `cart_count` (integer, optional)
- `subtotal_text` (string | null, optional)

## FAQ

### What does "Add Sennheiser US product to cart" do?

Put a product of Sennheiser's US store (www.sennheiser.com, the pro audio store) in the browser's guest cart, by its product page URL (as Search Sennheiser US products and Get Sennheiser US product return it), with a quantity. A product with several versions (colors, connectors) has one page per version: pass the URL of the version to add. No sign-in is needed. Returns the product's cart line after the add (quantity, unit price and price before a discount in US dollars), and the cart's item count and subtotal. A product the store does not sell online, or a quantity above the store's limit for one line, fails with a user error and adds nothing.

### How do I automatically add Sennheiser US product to cart on sennheiser.com?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/add_to_cart

### Is there a sennheiser.com API to add Sennheiser US product to cart?

You do not need one. "Add Sennheiser US product to cart" drives the real sennheiser.com pages in a browser, so it works whether or not sennheiser.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns url, line, added, currency, subtotal, tax_note, cart_count, subtotal_text, article_number.

### Do I need to be logged in to sennheiser.com?

No. It only uses pages of sennheiser.com that are reachable without signing in.

### Does it change anything on sennheiser.com, or only read data?

It makes changes on sennheiser.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sennheiser.com/add_to_cart
