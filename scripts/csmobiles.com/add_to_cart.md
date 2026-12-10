# Add CSMobiles product to cart

Automatically add CSMobiles product to cart on csmobiles.com. Puts one product of csmobiles.com (a Spanish electronics shop, prices in EUR) in the cart of the browser, signed out, from its URL or its id (the product_id of search-products), with a quantity. Returns the product's cart line after the add (quantity, unit price, line total) and the cart's item count, product subtotal, shipping and total. A quantity above the stock fails with the shop's message.

- Site: csmobiles.com
- Address: `reduck/csmobiles.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csmobiles.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/add_to_cart
```

## Input

- `url` (string, optional): The URL of the product page on csmobiles.com, as search-products returns it.
- `quantity` (integer, optional): How many to add. The shop refuses more than its stock.
- `product_id` (string, optional): The id of the product, as search-products returns it (for example 237291). Give url or product_id.

## Output

- `line` (object | null, required): The product's line in the cart after the add. Null when the cart does not show it.
- `total` (number | null, required): The total of the cart, VAT and shipping included.
- `currency` (string, required)
- `shipping` (number | null, required): The shipping cost the cart shows. Null when it shows none.
- `subtotal` (number | null, required)
- `cart_count` (integer | null, required): The number of items in the cart, every quantity counted.
- `product_id` (string, required)
- `quantity_added` (integer, required)

## FAQ

### What does "Add CSMobiles product to cart" do?

Puts one product of csmobiles.com (a Spanish electronics shop, prices in EUR) in the cart of the browser, signed out, from its URL or its id (the product_id of search-products), with a quantity. Returns the product's cart line after the add (quantity, unit price, line total) and the cart's item count, product subtotal, shipping and total. A quantity above the stock fails with the shop's message.

### How do I automatically add CSMobiles product to cart on csmobiles.com?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/add_to_cart

### Is there a csmobiles.com API to add CSMobiles product to cart?

You do not need one. "Add CSMobiles product to cart" drives the real csmobiles.com pages in a browser, so it works whether or not csmobiles.com offers an API for this.

### What information do I need to provide?

Optional: url, quantity, product_id.

### What does it return?

It returns line, total, currency, shipping, subtotal, cart_count, product_id, quantity_added.

### Do I need to be logged in to csmobiles.com?

No. It only uses pages of csmobiles.com that are reachable without signing in.

### Does it change anything on csmobiles.com, or only read data?

It makes changes on csmobiles.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csmobiles.com/add_to_cart
