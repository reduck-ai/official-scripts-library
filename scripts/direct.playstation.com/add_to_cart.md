# Add a product to the PlayStation Direct cart

Automatically add a product to the PlayStation Direct cart on direct.playstation.com. Puts one product of PlayStation Direct (direct.playstation.com, US store) in the guest cart of the browser (no sign-in), from its product page URL or its product code, with a quantity. Returns the cart line that holds it (its id, quantity, unit price and total) and the cart's unit count and total in USD. Run it on a device: the site refuses the add from a managed browser. A quantity above what one order can hold fails with an error that says so.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/direct.playstation.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/add_to_cart
```

## Input

- `url` (string, optional): The product page, as get-product, search-products or list_deals return it, for example https://direct.playstation.com/en-us/buy-games/marvels-spider-man-2-ps5. Give url or product_code.
- `quantity` (integer, optional): How many units to add. The cart holds at most max_order_quantity of a product (get-product), often 5.
- `product_code` (string, optional): The store's code of the product, for example 1000038005, as get-product returns it. Give url or product_code.

## Output

- `name` (string | null, required)
- `status` (string | null, required): The site's status code for the add, for example success.
- `currency` (string | null, required): ISO 4217 code (USD).
- `line_total` (number | null, required): The total of the cart line, in currency, after reductions.
- `list_price` (number | null, required): The regular price of one unit, in currency, as the cart line gives it.
- `unit_price` (number | null, required): The price of one unit today, in currency.
- `cart_item_id` (string, required): The number of the cart line that holds the product, as the site numbers the lines.
- `product_code` (string, required): The code of the product added.
- `cart_subtotal` (number | null, required): The total of the cart's products, in currency, after reductions, before shipping and tax.
- `line_quantity` (integer, required): The quantity of the cart line after the add; more than added_quantity when the cart already held the product.
- `added_quantity` (integer, required): The units the site added.
- `cart_item_count` (integer, required): The number of units in the cart after the add, all lines together.

## FAQ

### What does "Add a product to the PlayStation Direct cart" do?

Puts one product of PlayStation Direct (direct.playstation.com, US store) in the guest cart of the browser (no sign-in), from its product page URL or its product code, with a quantity. Returns the cart line that holds it (its id, quantity, unit price and total) and the cart's unit count and total in USD. Run it on a device: the site refuses the add from a managed browser. A quantity above what one order can hold fails with an error that says so.

### How do I automatically add a product to the PlayStation Direct cart on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/add_to_cart

### Is there a direct.playstation.com API to add a product to the PlayStation Direct cart?

You do not need one. "Add a product to the PlayStation Direct cart" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Optional: url, quantity, product_code.

### What does it return?

It returns name, status, currency, line_total, list_price, unit_price, cart_item_id, product_code, cart_subtotal, line_quantity, added_quantity, cart_item_count.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It makes changes on direct.playstation.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/add_to_cart
