# Add a Shure USA product to the cart

Automatically add a Shure USA product to the cart on shure.com. Put one product of the Shure US site (shure.com/en-US) in the cart of the browser, with no sign-in, from its product page URL and a quantity from 1 to 10. Pass a variant URL (?variant=<SKU>, as get-product returns it) to add one option of the product (colour, switch, cable). Returns the item the store put in the cart, its unit price, and the cart count and subtotal after the add.

- Site: shure.com
- Address: `reduck/shure.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shure.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shure.com/add_to_cart
```

## Input

- `url` (string, required): The product page on shure.com/en-US (for example https://www.shure.com/en-US/products/microphones/sm58), or a variant URL with ?variant=<SKU> to pick one option.
- `quantity` (integer, required): How many to add, from 1 to 10, as the quantity select of the page offers.

## Output

- `title` (string, required): The item's name as the cart writes it.
- `item_id` (string, required): The store's id of the item added (for example SHU SM58LC).
- `quantity` (integer, required): The quantity added.
- `cart_count` (integer, required): The number of items in the cart after the add.
- `cart_subtotal` (number, required): The cart subtotal after the add.
- `url` (string, optional): The product page the item was added from.
- `price` (number | null, optional): The unit price the product page shows.
- `currency` (string, optional): ISO code, USD.
- `image_url` (string | null, optional): The item picture of the cart.

## FAQ

### What does "Add a Shure USA product to the cart" do?

Put one product of the Shure US site (shure.com/en-US) in the cart of the browser, with no sign-in, from its product page URL and a quantity from 1 to 10. Pass a variant URL (?variant=<SKU>, as get-product returns it) to add one option of the product (colour, switch, cable). Returns the item the store put in the cart, its unit price, and the cart count and subtotal after the add.

### How do I automatically add a Shure USA product to the cart on shure.com?

Ask an AI agent connected to Reduck to run reduck/shure.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/add_to_cart

### Is there a shure.com API to add a Shure USA product to the cart?

You do not need one. "Add a Shure USA product to the cart" drives the real shure.com pages in a browser, so it works whether or not shure.com offers an API for this.

### What information do I need to provide?

Required: url, quantity.

### What does it return?

It returns url, price, title, item_id, currency, quantity, image_url, cart_count, cart_subtotal.

### Do I need to be logged in to shure.com?

No. It only uses pages of shure.com that are reachable without signing in.

### Does it change anything on shure.com, or only read data?

It makes changes on shure.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shure.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shure.com/add_to_cart
