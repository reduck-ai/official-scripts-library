# Add a device to the Consumer Cellular cart

Automatically add a device to the Consumer Cellular cart on consumercellular.com. Put one phone or device of Consumer Cellular (consumercellular.com) in the cart of the browser, signed in or not, as its product page's first step does: the variant (by its SKU from get-product, or by colour, size and condition; the page's first variant when none is given) and the payment plan (full price today, or EasyPay monthly payments). Each call adds one device line: the shop sells one device per line. Returns the line added (its item id, variant and price) and the cart after it. The shop asks for a cellular plan later, in its checkout; this script does not choose one and orders nothing. A variant out of stock, or an option the product does not have, fails with a clear error.

- Site: consumercellular.com
- Address: `reduck/consumercellular.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumercellular.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/add_to_cart
```

## Input

- `product` (string, required): The product URL (https://www.consumercellular.com/shopping/details/<id>) or its product id, as search-products and get-product return them.
- `sku` (string, optional): The variant's SKU, from get-product variants[].sku, e.g. eq-nw-02146. Overrides color, size and condition.
- `size` (string, optional): The size, as get-product gives it, e.g. 32 GB.
- `color` (string, optional): The colour name, as get-product gives it, e.g. Gray.
- `payment` (string, optional): full: the full price today (the page's default). easypay: EasyPay monthly payments.
- `condition` (string, optional): New or Certified Refurbished, as get-product gives it.

## Output

- `cart` (object, required)
- `added` (object, required)

## FAQ

### What does "Add a device to the Consumer Cellular cart" do?

Put one phone or device of Consumer Cellular (consumercellular.com) in the cart of the browser, signed in or not, as its product page's first step does: the variant (by its SKU from get-product, or by colour, size and condition; the page's first variant when none is given) and the payment plan (full price today, or EasyPay monthly payments). Each call adds one device line: the shop sells one device per line. Returns the line added (its item id, variant and price) and the cart after it. The shop asks for a cellular plan later, in its checkout; this script does not choose one and orders nothing. A variant out of stock, or an option the product does not have, fails with a clear error.

### How do I automatically add a device to the Consumer Cellular cart on consumercellular.com?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/add_to_cart

### Is there a consumercellular.com API to add a device to the Consumer Cellular cart?

You do not need one. "Add a device to the Consumer Cellular cart" drives the real consumercellular.com pages in a browser, so it works whether or not consumercellular.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: sku, size, color, payment, condition.

### What does it return?

It returns cart, added.

### Do I need to be logged in to consumercellular.com?

No. It only uses pages of consumercellular.com that are reachable without signing in.

### Does it change anything on consumercellular.com, or only read data?

It makes changes on consumercellular.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumercellular.com/add_to_cart
