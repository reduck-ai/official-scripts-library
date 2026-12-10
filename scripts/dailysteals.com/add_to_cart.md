# Add a Daily Steals product to the cart

Automatically add a Daily Steals product to the cart on dailysteals.com. Puts one product of Daily Steals (dailysteals.com) in the cart of the browser, from its URL or id (from search-products), with its options (option id to value id, as get-product returns them) and a quantity, through the Add to Cart form of the product page. Works without sign-in: the cart belongs to the browser. Returns the cart item added and the whole cart (items with product id, variant id, name, quantity, sale price). Throws a user error when an option is missing or the shop refuses the item (out of stock, a quantity above the stock).

- Site: dailysteals.com
- Address: `reduck/dailysteals.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dailysteals.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/add_to_cart
```

## Input

- `id` (string, optional): The product id from search-products or get-product. Give url or id.
- `url` (string, optional): The product page, https://dailysteals.com/products/<name>.html.
- `options` (object, optional): Each required option of the product: option id to value id, from get-product (options[].id and options[].values[].id).
- `quantity` (integer, optional)

## Output

- `items` (array, required)
- `product_id` (string, required)
- `cart_item_id` (string, required)
- `cart_id` (string | null, optional)
- `currency` (string, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer, optional)

## FAQ

### What does "Add a Daily Steals product to the cart" do?

Puts one product of Daily Steals (dailysteals.com) in the cart of the browser, from its URL or id (from search-products), with its options (option id to value id, as get-product returns them) and a quantity, through the Add to Cart form of the product page. Works without sign-in: the cart belongs to the browser. Returns the cart item added and the whole cart (items with product id, variant id, name, quantity, sale price). Throws a user error when an option is missing or the shop refuses the item (out of stock, a quantity above the stock).

### How do I automatically add a Daily Steals product to the cart on dailysteals.com?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/add_to_cart

### Is there a dailysteals.com API to add a Daily Steals product to the cart?

You do not need one. "Add a Daily Steals product to the cart" drives the real dailysteals.com pages in a browser, so it works whether or not dailysteals.com offers an API for this.

### What information do I need to provide?

Optional: id, url, options, quantity.

### What does it return?

It returns items, cart_id, currency, subtotal, cart_count, product_id, cart_item_id.

### Do I need to be logged in to dailysteals.com?

No. It only uses pages of dailysteals.com that are reachable without signing in.

### Does it change anything on dailysteals.com, or only read data?

It makes changes on dailysteals.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dailysteals.com/add_to_cart
