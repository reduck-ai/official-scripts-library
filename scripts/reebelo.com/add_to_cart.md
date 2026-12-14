# Add a Reebelo product to the cart

Automatically add a Reebelo product to the cart on reebelo.com. Add a product of Reebelo US (reebelo.com, refurbished and new tech) to the cart of the browser, by its URL or its SKU id, with an optional quantity. The product page adds one unit; a larger quantity is then set with the Qty menu of the cart page. Returns the cart item of the SKU (quantity, unit price, subtotal, sellers) and the whole cart (items, unit count, subtotal). Works without sign-in: the cart belongs to the browser. A SKU out of stock, or a quantity above the stock of its sellers, is refused.

- Site: reebelo.com
- Address: `reduck/reebelo.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reebelo.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reebelo.com/add_to_cart
```

## Input

- `id` (string, optional): The SKU id (sku-…) from search-products, list_deals or get-product. Used alone, or to check the SKU of url. Each option (storage, color, condition) is its own SKU.
- `url` (string, optional): The product page URL, https://reebelo.com/collections/<product>?skuId=<id>, as search-products and list_deals return it. Without skuId, the page's default SKU is added.
- `quantity` (integer, optional): How many to add to what the cart already holds of this SKU. Reebelo refuses more than its sellers have in stock.

## Output

- `id` (string, required): The SKU id that was added.
- `item` (any, required): The cart item of this SKU after the add.
- `items` (array, required): Every item of the cart after the add, one per SKU, as the cart page shows them.
- `currency` (string, required): The currency code, USD.
- `subtotal` (number | null, required): The cart subtotal, in currency, buyer protection fees included.
- `cart_count` (integer, required): The number of units in the cart.

## FAQ

### What does "Add a Reebelo product to the cart" do?

Add a product of Reebelo US (reebelo.com, refurbished and new tech) to the cart of the browser, by its URL or its SKU id, with an optional quantity. The product page adds one unit; a larger quantity is then set with the Qty menu of the cart page. Returns the cart item of the SKU (quantity, unit price, subtotal, sellers) and the whole cart (items, unit count, subtotal). Works without sign-in: the cart belongs to the browser. A SKU out of stock, or a quantity above the stock of its sellers, is refused.

### How do I automatically add a Reebelo product to the cart on reebelo.com?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/add_to_cart

### Is there a reebelo.com API to add a Reebelo product to the cart?

You do not need one. "Add a Reebelo product to the cart" drives the real reebelo.com pages in a browser, so it works whether or not reebelo.com offers an API for this.

### What information do I need to provide?

Optional: id, url, quantity.

### What does it return?

It returns id, item, items, currency, subtotal, cart_count.

### Do I need to be logged in to reebelo.com?

No. It only uses pages of reebelo.com that are reachable without signing in.

### Does it change anything on reebelo.com, or only read data?

It makes changes on reebelo.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reebelo.com/add_to_cart
