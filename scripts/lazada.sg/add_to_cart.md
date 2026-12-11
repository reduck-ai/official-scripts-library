# Add a Lazada Singapore product to the cart

Automatically add a Lazada Singapore product to the cart on lazada.sg. Put one product of Lazada Singapore in the cart of a browser that is not signed in, with its variant (sku_id, as get-product returns it) and a quantity. Returns the cart line of the product after the add: item and SKU ids, title, variant text, quantity in the cart, unit price and price before discount in SGD, seller, and the number of lines in the cart. Lazada keeps the cart of a browser that is not signed in in the storage of that browser: on a device the cart stays between runs, on a managed browser it ends with the run.

- Site: lazada.sg
- Address: `reduck/lazada.sg/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.sg/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.sg/add_to_cart
```

## Input

- `url` (string, optional): The URL of the product page, as search-products and get-product return it. Give url or item_id.
- `sku_id` (string, optional): The SKU id of the variant to add, from variations of get-product. Without it, the default variant of the product page.
- `item_id` (string, optional): The Lazada item id, the number after -i in the URL. Give url or item_id.
- `quantity` (integer, optional): The number of units to add.

## Output

- `sku_id` (string, required): The SKU id of the variant added.
- `item_id` (string, required): The item id of the product added.
- `cart_lines` (integer, required): The number of lines (variants) in the cart after the add.
- `cart_quantity` (integer, required): The quantity of this variant in the cart after the add: the quantity added, plus what the cart held before.
- `url` (string | null, optional): The product page of the variant.
- `price` (number | null, optional): The unit price of the cart line, in SGD.
- `title` (string | null, optional): The title of the product, as the cart shows it.
- `seller` (string | null, optional): The shop that sells the variant.
- `variant` (string | null, optional): The variant as the cart writes it, for example Black.
- `currency` (string, optional): SGD.
- `image_url` (string | null, optional): The picture of the cart line.
- `list_price` (number | null, optional): The unit price before the discount, in SGD. Null when the cart shows none.
- `price_text` (string | null, optional): The unit price as the cart writes it.

## FAQ

### What does "Add a Lazada Singapore product to the cart" do?

Put one product of Lazada Singapore in the cart of a browser that is not signed in, with its variant (sku_id, as get-product returns it) and a quantity. Returns the cart line of the product after the add: item and SKU ids, title, variant text, quantity in the cart, unit price and price before discount in SGD, seller, and the number of lines in the cart. Lazada keeps the cart of a browser that is not signed in in the storage of that browser: on a device the cart stays between runs, on a managed browser it ends with the run.

### How do I automatically add a Lazada Singapore product to the cart on lazada.sg?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/add_to_cart

### Is there a lazada.sg API to add a Lazada Singapore product to the cart?

You do not need one. "Add a Lazada Singapore product to the cart" drives the real lazada.sg pages in a browser, so it works whether or not lazada.sg offers an API for this.

### What information do I need to provide?

Optional: url, sku_id, item_id, quantity.

### What does it return?

It returns url, price, title, seller, sku_id, item_id, variant, currency, image_url, cart_lines, list_price, price_text, cart_quantity.

### Do I need to be logged in to lazada.sg?

No. It only uses pages of lazada.sg that are reachable without signing in.

### Does it change anything on lazada.sg, or only read data?

It makes changes on lazada.sg, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.sg/add_to_cart
