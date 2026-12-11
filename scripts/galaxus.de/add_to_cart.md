# Add Galaxus Germany product to cart

Automatically add Galaxus Germany product to cart on galaxus.de. Add one product to the cart of a browser that is not signed in on Galaxus Germany (galaxus.de), from its product link or product number, with a quantity. Each version of a product (colour, size) has its own product number: give the number of the version. The product page's main offer is added (Galaxus or a marketplace seller). Returns the product's cart line after the add (name, quantity, unit price, line total and line total before a discount in euros, maximum order quantity, kind of offer), the number of items in the cart and the cart total. A quantity above the product's limit fails with the site's message. No sign-in is necessary.

- Site: galaxus.de
- Address: `reduck/galaxus.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.de/add_to_cart
```

## Input

- `url` (string, optional): Link to a product page of galaxus.de (a /product/ link). When given, product_id is not used.
- `quantity` (integer, optional): How many to add. The site caps each product at a maximum order quantity (max_quantity in the output): it puts at most that many in the cart, and refuses the add when the line is already at the maximum.
- `product_id` (string, optional): Galaxus product number, e.g. 22602615 (the number at the end of a product link).

## Output

- `line` (object | null, required): The product's cart line after the add; null if the cart does not show it.
- `currency` (string, required): Currency code of the prices (EUR).
- `cart_count` (integer | null, required): Number of items in the cart, all products together.
- `cart_total` (number | null, required): Total of the cart with VAT.
- `product_id` (string, required): Product number that was added.
- `quantity_added` (integer, required): The quantity sent to the cart by this call.

## FAQ

### What does "Add Galaxus Germany product to cart" do?

Add one product to the cart of a browser that is not signed in on Galaxus Germany (galaxus.de), from its product link or product number, with a quantity. Each version of a product (colour, size) has its own product number: give the number of the version. The product page's main offer is added (Galaxus or a marketplace seller). Returns the product's cart line after the add (name, quantity, unit price, line total and line total before a discount in euros, maximum order quantity, kind of offer), the number of items in the cart and the cart total. A quantity above the product's limit fails with the site's message. No sign-in is necessary.

### How do I automatically add Galaxus Germany product to cart on galaxus.de?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/add_to_cart

### Is there a galaxus.de API to add Galaxus Germany product to cart?

You do not need one. "Add Galaxus Germany product to cart" drives the real galaxus.de pages in a browser, so it works whether or not galaxus.de offers an API for this.

### What information do I need to provide?

Optional: url, quantity, product_id.

### What does it return?

It returns line, currency, cart_count, cart_total, product_id, quantity_added.

### Do I need to be logged in to galaxus.de?

No. It only uses pages of galaxus.de that are reachable without signing in.

### Does it change anything on galaxus.de, or only read data?

It makes changes on galaxus.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.de/add_to_cart
