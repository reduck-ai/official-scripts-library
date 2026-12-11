# Add Mango product to bag

Automatically add Mango product to bag on mango.com. Add one size of a Mango product to the guest shopping bag of this browser, from the product link (as Search Mango products or Get Mango product return it) and a size id from Get Mango product, with a quantity from 1 to 10, and return the bag as the shop holds it afterwards: the item count, the subtotal and total with delivery and their currency, and each line with its item id, product id, color id, size id, quantity, price and stock state. A product with one size needs no size id. A size that is out of stock or that the product does not have fails with an error that lists the sizes. No sign-in is needed. Nothing is paid or ordered.

- Site: mango.com
- Address: `reduck/mango.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mango.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mango.com/add_to_cart
```

## Input

- `url` (string, required): Link of the product page in the color to add, for example https://shop.mango.com/us/en/p/women/jewellery/earrings/double-hoop-stainless-steel-earrings/37035993/OR/00.
- `size_id` (string, optional): Size id from Get Mango product (sizes[].id), for example 20. Leave it out for a product with one size.
- `quantity` (integer, optional): Units to add.

## Output

- `items` (array, required): Lines of the bag after the add.
- `size_id` (string, required)
- `color_id` (string, required)
- `product_id` (string, required)
- `quantity_added` (integer, required): Units the shop accepted in this run.
- `total` (number | null, optional): Total with delivery, as the bag shows it.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): Items total.
- `total_items` (integer | null, optional): Units in the bag after the add.
- `delivery_cost` (number | null, optional)

## FAQ

### What does "Add Mango product to bag" do?

Add one size of a Mango product to the guest shopping bag of this browser, from the product link (as Search Mango products or Get Mango product return it) and a size id from Get Mango product, with a quantity from 1 to 10, and return the bag as the shop holds it afterwards: the item count, the subtotal and total with delivery and their currency, and each line with its item id, product id, color id, size id, quantity, price and stock state. A product with one size needs no size id. A size that is out of stock or that the product does not have fails with an error that lists the sizes. No sign-in is needed. Nothing is paid or ordered.

### How do I automatically add Mango product to bag on mango.com?

Ask an AI agent connected to Reduck to run reduck/mango.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/add_to_cart

### Is there a mango.com API to add Mango product to bag?

You do not need one. "Add Mango product to bag" drives the real mango.com pages in a browser, so it works whether or not mango.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: size_id, quantity.

### What does it return?

It returns items, total, size_id, color_id, currency, subtotal, product_id, total_items, delivery_cost, quantity_added.

### Do I need to be logged in to mango.com?

No. It only uses pages of mango.com that are reachable without signing in.

### Does it change anything on mango.com, or only read data?

It makes changes on mango.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mango.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mango.com/add_to_cart
