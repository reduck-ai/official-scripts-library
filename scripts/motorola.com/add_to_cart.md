# Add a product to the Motorola US cart

Automatically add a product to the Motorola US cart on motorola.com. Put one product of Motorola's US store (motorola.com/us) in the cart of this browser, as a guest with no account, from its product URL with the part number of the variant (pn, as search-products, list_deals and get-product give it), with a quantity. A phone is added without a trade-in. Returns the line added (part number, name, colour, storage, quantity, the most Motorola sells per order, unit price, regular unit price, line price, discount) and every line of the cart, with the item count, subtotal, savings and total in US dollars. Lines already in the cart stay. Nothing is ordered or paid. A URL without a part number fails; a quantity or product Motorola refuses fails with Motorola's reason.

- Site: motorola.com
- Address: `reduck/motorola.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/motorola.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/motorola.com/add_to_cart
```

## Input

- `url` (string, required): A Motorola US product URL with the part number of the variant to add, e.g. https://www.motorola.com/us/en/p/phones/moto-g/moto-g-play-2026/pmipmja42mq?pn=PB9H0004US. Each colour and storage has its own part number (get-product).
- `quantity` (integer, optional): Units to add, 1 to 3: Motorola sells at most 3 units of a product per order (max_quantity of the line).

## Output

- `line` (any, required)
- `lines` (array, required)
- `product_id` (string, required)
- `count` (integer | null, optional)
- `total` (number | null, optional): In US dollars, before tax and shipping.
- `savings` (number | null, optional): Instant savings, in US dollars.
- `cart_url` (string, optional)
- `currency` (string | null, optional)
- `quantity` (integer | null, optional)
- `subtotal` (number | null, optional): In US dollars, at regular prices.

## FAQ

### What does "Add a product to the Motorola US cart" do?

Put one product of Motorola's US store (motorola.com/us) in the cart of this browser, as a guest with no account, from its product URL with the part number of the variant (pn, as search-products, list_deals and get-product give it), with a quantity. A phone is added without a trade-in. Returns the line added (part number, name, colour, storage, quantity, the most Motorola sells per order, unit price, regular unit price, line price, discount) and every line of the cart, with the item count, subtotal, savings and total in US dollars. Lines already in the cart stay. Nothing is ordered or paid. A URL without a part number fails; a quantity or product Motorola refuses fails with Motorola's reason.

### How do I automatically add a product to the Motorola US cart on motorola.com?

Ask an AI agent connected to Reduck to run reduck/motorola.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/add_to_cart

### Is there a motorola.com API to add a product to the Motorola US cart?

You do not need one. "Add a product to the Motorola US cart" drives the real motorola.com pages in a browser, so it works whether or not motorola.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns line, count, lines, total, savings, cart_url, currency, quantity, subtotal, product_id.

### Do I need to be logged in to motorola.com?

No. It only uses pages of motorola.com that are reachable without signing in.

### Does it change anything on motorola.com, or only read data?

It makes changes on motorola.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/motorola.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/motorola.com/add_to_cart
