# Add a Sony Store Germany product to the cart

Automatically add a Sony Store Germany product to the cart on sony.de. Puts one product of the Sony Store Germany (sony.de/store) in the guest cart of the browser, from its product code or its link, with a quantity. The code names the colour or size (get-product lists the variants). Returns the product's cart line after the add (quantity, unit price, line price), and the cart's line count and subtotal. The store sells at most a few items of a product per order (5 for most): a larger quantity is refused.

- Site: sony.de
- Address: `reduck/sony.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sony.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sony.de/add_to_cart
```

## Input

- `product` (string, required): The Sony Store code of the product to add (wh1000xm5b.ce7: the code names the colour or size), or the link of its page (a store link, a permalink, or a www.sony.de/electronics/... link with sku=). sony.de/search-products and sony.de/get-product give both.
- `quantity` (integer, optional): How many to add.

## Output

- `line` (object, required): The product's line in the cart after the add.
- `cart_url` (string, required): The link of the cart page.
- `currency` (string | null, required): The currency code of the prices (EUR).
- `subtotal` (number | null, required): The total of the cart's items, before delivery.
- `cart_count` (integer | null, required): How many lines (products) the whole cart holds, as the store counts them.
- `product_id` (string, required): The Sony Store code of the product added.
- `added_quantity` (integer, required): How many the store added, as its answer says (it can be fewer than asked when the stock or a per-order limit is lower).
- `subtotal_text` (string | null, optional): The subtotal as the store writes it (1.299,00 €).

## FAQ

### What does "Add a Sony Store Germany product to the cart" do?

Puts one product of the Sony Store Germany (sony.de/store) in the guest cart of the browser, from its product code or its link, with a quantity. The code names the colour or size (get-product lists the variants). Returns the product's cart line after the add (quantity, unit price, line price), and the cart's line count and subtotal. The store sells at most a few items of a product per order (5 for most): a larger quantity is refused.

### How do I automatically add a Sony Store Germany product to the cart on sony.de?

Ask an AI agent connected to Reduck to run reduck/sony.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/add_to_cart

### Is there a sony.de API to add a Sony Store Germany product to the cart?

You do not need one. "Add a Sony Store Germany product to the cart" drives the real sony.de pages in a browser, so it works whether or not sony.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns line, cart_url, currency, subtotal, cart_count, product_id, subtotal_text, added_quantity.

### Do I need to be logged in to sony.de?

No. It only uses pages of sony.de that are reachable without signing in.

### Does it change anything on sony.de, or only read data?

It makes changes on sony.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sony.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sony.de/add_to_cart
