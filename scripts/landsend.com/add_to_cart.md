# Add a product to the Lands' End cart

Automatically add a product to the Lands' End cart on landsend.com. Add a Lands' End product in one color and size to your bag, and see the bag after.

- Site: landsend.com
- Address: `reduck/landsend.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Get the product number and the size id from Get Lands' End product, then give a quantity from 1 to 10. It adds the product to the bag of this browser, and lines already in the bag stay. An offer that is not available fails and adds nothing. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/landsend.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/landsend.com/add_to_cart
```

## Input

- `product` (string, required): Product number (the digits after id_ in a product link, for example 367559) or the product link.
- `offerId` (string, optional): The sku of the color and size to add, from the variants of Get Lands' End product.
- `quantity` (integer, optional): How many to add.

## Output

- `name` (string | null, required)
- `added` (boolean, required): True when the bag now holds a line of this offer.
- `count` (integer, required): Number of units in the bag.
- `lines` (array, required)
- `total` (number | null, required): Item subtotal in US dollars, before promotion codes, shipping and tax.
- `offerId` (string, required)
- `productId` (string, required)

## FAQ

### What does "Add a product to the Lands' End cart" do?

Add one offer (a color in a size) of a Lands' End (landsend.com, US) product to the shopping bag of this browser, and return the bag as the site holds it afterwards. Give the product number or link and the offerId (the sku), both from Get Lands' End product, and a quantity from 1 to 10. The offerId can be left out only for a product with a single offer. Returns the product number, offer id, name, whether the bag now holds the offer, and the bag: the number of units, the item subtotal before promotion codes, shipping and tax, and each line with its line id, product number, offer id, name, seller, quantity, unit price and line price in US dollars. Works as a guest, with no account: lines already in the bag stay and are listed too. Nothing is paid or ordered. An unknown product, an offerId of another product, a missing offerId, or an offer that is not available to order fails with a message that says so, and adds nothing.

### How do I automatically add a product to the Lands' End cart on landsend.com?

Ask an AI agent connected to Reduck to run reduck/landsend.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/add_to_cart

### Is there a landsend.com API to add a product to the Lands' End cart?

You do not need one. "Add a product to the Lands' End cart" drives the real landsend.com pages in a browser, so it works whether or not landsend.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: offerId, quantity.

### What does it return?

It returns name, added, count, lines, total, offerId, productId.

### Do I need to be logged in to landsend.com?

No. It only uses pages of landsend.com that are reachable without signing in.

### Does it change anything on landsend.com, or only read data?

It makes changes on landsend.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/landsend.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/landsend.com/add_to_cart
