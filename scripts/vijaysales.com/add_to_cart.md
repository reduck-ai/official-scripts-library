# Add to Vijay Sales cart

Automatically add to Vijay Sales cart on vijaysales.com. Add one unit of a Vijay Sales product to a guest cart and get the cart with prices in rupees.

- Site: vijaysales.com
- Address: `reduck/vijaysales.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give the product code or link. The scripts keep their own guest cart for this browser, apart from the cart the site's pages show, and lines already in it stay. A product that is unknown or that the store refuses gives an error. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/vijaysales.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/vijaysales.com/add_to_cart
```

## Input

- `product` (string, required): The product's code (e.g. 245125, from Search Vijay Sales products) or a vijaysales.com product link.

## Output

- `sku` (string, required)
- `count` (integer, required)
- `lines` (array, required)
- `quantity_in_cart` (integer, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Add to Vijay Sales cart" do?

Add one unit of a Vijay Sales (vijaysales.com, India) product, by its code or product link, to the guest cart these scripts keep for this browser (created on first use, apart from the cart the site's own pages show), and return the cart afterwards: each line with its product code, name, quantity, prices in rupees and a review_hash, plus the item count, subtotal and total. Lines already in it stay. Nothing is paid or ordered. An unknown product or one the store refuses to add fails with an error.

### How do I automatically add to Vijay Sales cart on vijaysales.com?

Ask an AI agent connected to Reduck to run reduck/vijaysales.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/vijaysales.com/add_to_cart

### Is there a vijaysales.com API to add to Vijay Sales cart?

You do not need one. "Add to Vijay Sales cart" drives the real vijaysales.com pages in a browser, so it works whether or not vijaysales.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns sku, count, lines, total, currency, subtotal, quantity_in_cart.

### Do I need to be logged in to vijaysales.com?

No. It only uses pages of vijaysales.com that are reachable without signing in.

### Does it change anything on vijaysales.com, or only read data?

It makes changes on vijaysales.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/vijaysales.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/vijaysales.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/vijaysales.com/add_to_cart
