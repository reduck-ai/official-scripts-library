# Add a product to the Flying Tiger cart

Automatically add a product to the Flying Tiger cart on flyingtiger.com. Add a Flying Tiger Copenhagen product to your cart and get the cart with its total.

- Site: flyingtiger.com
- Address: `reduck/flyingtiger.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give the product's link or handle and a quantity from 1 to 10. For a product with several variants, give the id of one, from the get-product script. A sold-out variant or an unknown product gives an error. Lines already in the cart stay. It adds the product to the cart of this browser, as a guest. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flyingtiger.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/add_to_cart
```

## Input

- `product` (string, required): The product handle (from search-products) or the link of its page on flyingtiger.com.
- `offerId` (string, optional): The id of the variant to add (id of a variant in get-product). Needed when the product has more than one.
- `quantity` (integer, optional): How many to add, 1 to 10.

## Output

- `name` (string | null, required)
- `added` (integer, required): Number of units added.
- `count` (integer, required): The number of items in the cart after the add, all quantities added.
- `lines` (array, required)
- `total` (number | null, required): The cart total, in the currency below.
- `offerId` (string, required): The id of the variant that was added.
- `currency` (string | null, required)
- `productId` (string, required)

## FAQ

### What does "Add a product to the Flying Tiger cart" do?

Add a Flying Tiger Copenhagen (flyingtiger.com) product to the cart of this browser, as a guest, from its handle or page link, with a quantity from 1 to 10. A product with several variants needs the offerId of one, from get-product. Gives the product id, offer id, name, the number of units added, and the cart: item count, total and each line. An unknown product, a variant that is sold out, or a quantity the site refuses gives an error that says so. Lines already in the cart stay. Nothing is paid or ordered.

### How do I automatically add a product to the Flying Tiger cart on flyingtiger.com?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/add_to_cart

### Is there a flyingtiger.com API to add a product to the Flying Tiger cart?

You do not need one. "Add a product to the Flying Tiger cart" drives the real flyingtiger.com pages in a browser, so it works whether or not flyingtiger.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: offerId, quantity.

### What does it return?

It returns name, added, count, lines, total, offerId, currency, productId.

### Do I need to be logged in to flyingtiger.com?

No. It only uses pages of flyingtiger.com that are reachable without signing in.

### Does it change anything on flyingtiger.com, or only read data?

It makes changes on flyingtiger.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flyingtiger.com/add_to_cart
