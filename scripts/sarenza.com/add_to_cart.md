# Add a Sarenza product to the cart

Automatically add a Sarenza product to the cart on sarenza.com. Put one product of Sarenza France (www.sarenza.com) in the cart of the browser, signed in or not, in one size. It opens the product page with the size chosen and clicks Ajouter au panier, once per unit (the page adds one unit at a time). Give the product by link or id (PCID_..., as search-products and get-product give it) and the size as get-product lists it (for example 38 or 37 1/3; T.U for one size). Returns the cart line of that size after the add (item id, variant id, quantity, price) and the number of units and the subtotal of the cart, in EUR. A size that is sold out or that the product does not have gives an error with the sizes in stock. A cloud browser has a new, empty cart at each run.

- Site: sarenza.com
- Address: `reduck/sarenza.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sarenza.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sarenza.com/add_to_cart
```

## Input

- `size` (string, required): The size as get-product lists it in sizes, for example 38, 37 1/3, M or T.U.
- `url` (string, optional): A product page of Sarenza France. Give url or product_id.
- `quantity` (integer, optional): How many units to add. The page adds one unit per click.
- `product_id` (string, optional): The product id of one colour, for example PCID_1014372001. Give url or product_id.

## Output

- `line` (object | null, required): The line of this size in the cart after the add.
- `size` (string, required)
- `product_id` (string, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The products of the cart, in EUR.
- `cart_count` (integer, optional)
- `variant_id` (string, optional): The id of the size of the product.

## FAQ

### What does "Add a Sarenza product to the cart" do?

Put one product of Sarenza France (www.sarenza.com) in the cart of the browser, signed in or not, in one size. It opens the product page with the size chosen and clicks Ajouter au panier, once per unit (the page adds one unit at a time). Give the product by link or id (PCID_..., as search-products and get-product give it) and the size as get-product lists it (for example 38 or 37 1/3; T.U for one size). Returns the cart line of that size after the add (item id, variant id, quantity, price) and the number of units and the subtotal of the cart, in EUR. A size that is sold out or that the product does not have gives an error with the sizes in stock. A cloud browser has a new, empty cart at each run.

### How do I automatically add a Sarenza product to the cart on sarenza.com?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/add_to_cart

### Is there a sarenza.com API to add a Sarenza product to the cart?

You do not need one. "Add a Sarenza product to the cart" drives the real sarenza.com pages in a browser, so it works whether or not sarenza.com offers an API for this.

### What information do I need to provide?

Required: size. Optional: url, quantity, product_id.

### What does it return?

It returns line, size, currency, subtotal, cart_count, product_id, variant_id.

### Do I need to be logged in to sarenza.com?

No. It only uses pages of sarenza.com that are reachable without signing in.

### Does it change anything on sarenza.com, or only read data?

It makes changes on sarenza.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sarenza.com/add_to_cart
