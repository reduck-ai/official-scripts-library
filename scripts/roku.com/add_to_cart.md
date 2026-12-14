# Add to Roku cart

Automatically add to Roku cart on roku.com. Put one Roku US store product in the cart of this browser (no sign-in needed), from its product page URL and SKU (for a page that sells several sizes, the SKU of the size; get-product lists them in variants), one unit per press of the page's Add to cart button, as many times as quantity says. Returns the cart as the store holds it after the last add: each line's SKU and quantity. The product must be sold now (its button says Add to cart or Backorder); otherwise the run is refused.

- Site: roku.com
- Address: `reduck/roku.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/roku.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/roku.com/add_to_cart
```

## Input

- `sku` (string, required): The SKU to add, for example 3840R (get-product gives it, and the SKU of each size in variants).
- `url` (string, required): The product page on www.roku.com, for example https://www.roku.com/products/players/roku-streaming-stick.
- `quantity` (integer, optional): Units to add; the store limits most products to 3 per customer.

## Output

- `sku` (string, required)
- `cart` (array, required): Every line of the cart as the store holds it.
- `added` (integer, required)
- `quantity_in_cart` (integer | null, optional): The quantity of this SKU in the cart after the adds.

## FAQ

### What does "Add to Roku cart" do?

Put one Roku US store product in the cart of this browser (no sign-in needed), from its product page URL and SKU (for a page that sells several sizes, the SKU of the size; get-product lists them in variants), one unit per press of the page's Add to cart button, as many times as quantity says. Returns the cart as the store holds it after the last add: each line's SKU and quantity. The product must be sold now (its button says Add to cart or Backorder); otherwise the run is refused.

### How do I automatically add to Roku cart on roku.com?

Ask an AI agent connected to Reduck to run reduck/roku.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/add_to_cart

### Is there a roku.com API to add to Roku cart?

You do not need one. "Add to Roku cart" drives the real roku.com pages in a browser, so it works whether or not roku.com offers an API for this.

### What information do I need to provide?

Required: url, sku. Optional: quantity.

### What does it return?

It returns sku, cart, added, quantity_in_cart.

### Do I need to be logged in to roku.com?

No. It only uses pages of roku.com that are reachable without signing in.

### Does it change anything on roku.com, or only read data?

It makes changes on roku.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/roku.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/roku.com/add_to_cart
