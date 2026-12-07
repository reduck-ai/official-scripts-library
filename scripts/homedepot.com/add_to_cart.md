# Add a product to the Home Depot cart

Automatically add a product to the Home Depot cart on homedepot.com. Add a Home Depot product to the cart for delivery and get the whole cart back.

- Site: homedepot.com
- Address: `reduck/homedepot.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give it the product id or link and a quantity from 1 to 10. It adds the product to the cart of the browser and never checks out. A product that cannot be bought online, a quantity above the product's limit per order, or a link that is not a product page is refused. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.com/add_to_cart
```

## Input

- `product` (string, required): The itemId (e.g. "342705642") or a product link from Search Home Depot products.
- `quantity` (integer, optional)

## Output

- `added` (boolean, required)
- `count` (number, required)
- `lines` (array, required)
- `productId` (string, required)
- `name` (string | null, optional)
- `total` (number | null, optional)
- `offerId` (string | null, optional)

## FAQ

### What does "Add a product to the Home Depot cart" do?

Adds a homedepot.com product (itemId or product link) to this browser's cart for delivery, in a quantity of 1 to 10, then returns the whole cart. A product that cannot be bought online, a quantity above the product's per-order limit, or a link that is not a product page is refused with a clear message. It never checks out.

### How do I automatically add a product to the Home Depot cart on homedepot.com?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/add_to_cart

### Is there a homedepot.com API to add a product to the Home Depot cart?

You do not need one. "Add a product to the Home Depot cart" drives the real homedepot.com pages in a browser, so it works whether or not homedepot.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns name, added, count, lines, total, offerId, productId.

### Do I need to be logged in to homedepot.com?

No. It only uses pages of homedepot.com that are reachable without signing in.

### Does it change anything on homedepot.com, or only read data?

It makes changes on homedepot.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.com/add_to_cart
