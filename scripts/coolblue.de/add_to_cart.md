# Add to Coolblue Germany cart

Automatically add to Coolblue Germany cart on coolblue.de. Add a product to the Coolblue Germany cart of this browser and get the cart as it is after.

- Site: coolblue.de
- Address: `reduck/coolblue.de/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to fill a cart before you buy. Give the product number or link and a quantity from 1 to 10. It adds the product to the cart as you; lines already in the cart stay. A product that is out of stock or not sold online fails with an error. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.de/add_to_cart
```

## Input

- `product` (string, required): Coolblue product number (the product_id of Search Coolblue Germany products) or a coolblue.de product link.
- `quantity` (integer, optional): How many to add, 1 to 10.

## Output

- `name` (string | null, required)
- `added` (boolean, required)
- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `offerId` (string | null, required)
- `productId` (string, required)

## FAQ

### What does "Add to Coolblue Germany cart" do?

Add a Coolblue Germany (coolblue.de) product to the shopping cart from its product number or product link, with an optional quantity from 1 to 10, and return the cart as the site holds it afterwards: each line with its line id, product number, name, quantity, unit price, line price in euros and a review_hash (pass it to Remove from Coolblue Germany cart), plus the item count and total. Works as a guest: the cart lives in the browser, so lines already in it stay and are listed too. Nothing is paid or ordered. A product with no add button (out of stock, not sold online) or an unknown product number fails with an error.

### How do I automatically add to Coolblue Germany cart on coolblue.de?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/add_to_cart

### Is there a coolblue.de API to add to Coolblue Germany cart?

You do not need one. "Add to Coolblue Germany cart" drives the real coolblue.de pages in a browser, so it works whether or not coolblue.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns name, added, count, lines, total, offerId, productId.

### Do I need to be logged in to coolblue.de?

No. It only uses pages of coolblue.de that are reachable without signing in.

### Does it change anything on coolblue.de, or only read data?

It makes changes on coolblue.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.de/add_to_cart
