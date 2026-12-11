# Add a JouéClub product to the cart

Automatically add a JouéClub product to the cart on joueclub.fr. Puts a product of the JouéClub (joueclub.fr) toy shop in the cart of a browser that is not signed in, for delivery (En livraison), from its link or its EAN, with a quantity. Returns the cart line of the product after the add (line key, EAN, name, quantity, unit price with VAT and the price before a discount, line price), the item count, line count, subtotal, total and savings of the cart. A product the shop cannot deliver now (out of online stock, store only) fails with an error that says so. Run it on a managed browser in France (browser cloud, country FR) so that each run starts from an empty cart.

- Site: joueclub.fr
- Address: `reduck/joueclub.fr/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joueclub.fr/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/add_to_cart
```

## Input

- `url` (string, optional): The product page on www.joueclub.fr, as url of search-products or get-product: it ends with -<EAN>.html.
- `quantity` (integer, optional): How many items to add.
- `product_id` (string, optional): The EAN of the product, as product_id of search-products. Give url or product_id.

## Output

- `url` (string, required)
- `line` (object, required): The delivery line of the product after the add: its quantity counts the items the cart held before too.
- `total` (number | null, required): The amount to pay, without delivery costs.
- `cart_url` (string, required)
- `currency` (string, required): ISO 4217 code, EUR.
- `subtotal` (number | null, required): The amount of the lines, with VAT.
- `cart_count` (integer, required): How many items the cart holds, all lines together.
- `line_count` (integer, required)
- `product_id` (string | null, required): The EAN of the product added.
- `added_quantity` (integer, required)
- `savings` (number | null, optional): Vous économisez: the discounts of the cart. Null without one.

## FAQ

### What does "Add a JouéClub product to the cart" do?

Puts a product of the JouéClub (joueclub.fr) toy shop in the cart of a browser that is not signed in, for delivery (En livraison), from its link or its EAN, with a quantity. Returns the cart line of the product after the add (line key, EAN, name, quantity, unit price with VAT and the price before a discount, line price), the item count, line count, subtotal, total and savings of the cart. A product the shop cannot deliver now (out of online stock, store only) fails with an error that says so. Run it on a managed browser in France (browser cloud, country FR) so that each run starts from an empty cart.

### How do I automatically add a JouéClub product to the cart on joueclub.fr?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/add_to_cart

### Is there a joueclub.fr API to add a JouéClub product to the cart?

You do not need one. "Add a JouéClub product to the cart" drives the real joueclub.fr pages in a browser, so it works whether or not joueclub.fr offers an API for this.

### What information do I need to provide?

Optional: url, quantity, product_id.

### What does it return?

It returns url, line, total, savings, cart_url, currency, subtotal, cart_count, line_count, product_id, added_quantity.

### Do I need to be logged in to joueclub.fr?

No. It only uses pages of joueclub.fr that are reachable without signing in.

### Does it change anything on joueclub.fr, or only read data?

It makes changes on joueclub.fr, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joueclub.fr/add_to_cart
