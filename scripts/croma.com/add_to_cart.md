# Add to Croma cart

Automatically add to Croma cart on croma.com. Add one unit of a Croma product to the cart and get the cart with prices in rupees.

- Site: croma.com
- Address: `reduck/croma.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to fill a cart on Croma (India) before you check out yourself. Give it the product code or link. It clicks the Add to cart button of the product page, and lines already in the cart stay. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/croma.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/croma.com/add_to_cart
```

## Input

- `product` (string, required): The product's code (e.g. 318486, from Search Croma products) or a croma.com product link.

## Output

- `sku` (string, required)
- `count` (integer, required)
- `lines` (array, required)
- `quantity_in_cart` (integer, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `delivery` (number | null, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Add to Croma cart" do?

Add one unit of a Croma (croma.com, India) product to the shopping cart with the product page's own Add to cart button, by its code or product link, and return the cart afterwards: each line with its entry number, product code, name, quantity, prices in rupees and a review_hash, plus the item count, subtotal, delivery and total. Works as a guest: lines already in the cart stay. Nothing is paid or ordered. An unknown product or one that cannot be bought fails with an error.

### How do I automatically add to Croma cart on croma.com?

Ask an AI agent connected to Reduck to run reduck/croma.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/add_to_cart

### Is there a croma.com API to add to Croma cart?

You do not need one. "Add to Croma cart" drives the real croma.com pages in a browser, so it works whether or not croma.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns sku, count, lines, total, currency, delivery, subtotal, quantity_in_cart.

### Do I need to be logged in to croma.com?

No. It only uses pages of croma.com that are reachable without signing in.

### Does it change anything on croma.com, or only read data?

It makes changes on croma.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/croma.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/croma.com/add_to_cart
