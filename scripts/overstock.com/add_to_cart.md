# Add to Overstock cart

Automatically add to Overstock cart on overstock.com. Add an Overstock product to the cart of this browser and get the cart after the add.

- Site: overstock.com
- Address: `reduck/overstock.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to prepare a cart on Overstock from a product id or link, with a quantity from 1 to 10. A product with colors or sizes needs an option id from the get-product script. If the product or option is unknown, or the quantity is above the stock, nothing is added and the error says why. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/overstock.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/overstock.com/add_to_cart
```

## Input

- `product` (string, required): The product id (from search-products) or the link of its page on overstock.com.
- `optionId` (string, optional): The id of the option to add (a variant id from get-product). Needed when the product has more than one option.
- `quantity` (integer, optional): How many to add.

## Output

- `name` (string | null, required)
- `added` (boolean, required)
- `count` (integer, required): The number of items in the cart after the add, all quantities added.
- `lines` (array, required)
- `total` (number | null, required): The estimated cart total in US dollars, before taxes.
- `offerId` (string | null, required): The option id that was added.
- `productId` (string | null, required)

## FAQ

### What does "Add to Overstock cart" do?

Add an Overstock product to the cart of this browser, from its id or page link, with a quantity from 1 to 10. A product sold in several options (color, size) needs optionId, from get-product. Gives the cart after the add. An unknown product, an unknown option, a missing option, an option that cannot be bought, or a quantity above the stock gives an error that says so, and nothing is added.

### How do I automatically add to Overstock cart on overstock.com?

Ask an AI agent connected to Reduck to run reduck/overstock.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/overstock.com/add_to_cart

### Is there a overstock.com API to add to Overstock cart?

You do not need one. "Add to Overstock cart" drives the real overstock.com pages in a browser, so it works whether or not overstock.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: optionId, quantity.

### What does it return?

It returns name, added, count, lines, total, offerId, productId.

### Do I need to be logged in to overstock.com?

No. It only uses pages of overstock.com that are reachable without signing in.

### Does it change anything on overstock.com, or only read data?

It makes changes on overstock.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/overstock.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/overstock.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/overstock.com/add_to_cart
