# Add a Cider product to the cart

Automatically add a Cider product to the cart on shopcider.com. Put one product of the Cider store (shopcider.com) in the cart of this browser, without signing in: the product by its page link, its colour by styleId and its size by skuId (both from Get Cider product), and a quantity, added one at a time as the page's button does. Returns the product, colour and size as the site names them, the quantity added, the quantity of that size now in the cart and its cart line id. A size that is sold out, or a skuId or styleId the product does not have, fails with an error that says so and adds nothing.

- Site: shopcider.com
- Address: `reduck/shopcider.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shopcider.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shopcider.com/add_to_cart
```

## Input

- `sku_id` (integer, required): skuId of the size in that colour, from Get Cider product (also for a one-size product).
- `product` (string, required): Link of a Cider product page (https://www.shopcider.com/goods/<name>-<id>), as Search Cider products or Get Cider product give it.
- `quantity` (integer, optional): How many to add.
- `style_id` (integer, optional): styleId of the colour, from Get Cider product. Default: the style_id of the link, else the colour the page selects.

## Output

- `sku_id` (integer, required)
- `product_id` (string, required)
- `quantity_added` (integer, required)
- `name` (string | null, optional)
- `size` (string | null, optional): As the site writes it.
- `color` (string | null, optional): As the site writes it, for example Couleur:Beige.
- `cart_id` (string | null, optional): Cider's id of the cart line.
- `style_id` (integer | null, optional)
- `quantity_in_cart` (integer | null, optional): Quantity of this size in the cart after the add.

## FAQ

### What does "Add a Cider product to the cart" do?

Put one product of the Cider store (shopcider.com) in the cart of this browser, without signing in: the product by its page link, its colour by styleId and its size by skuId (both from Get Cider product), and a quantity, added one at a time as the page's button does. Returns the product, colour and size as the site names them, the quantity added, the quantity of that size now in the cart and its cart line id. A size that is sold out, or a skuId or styleId the product does not have, fails with an error that says so and adds nothing.

### How do I automatically add a Cider product to the cart on shopcider.com?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/add_to_cart

### Is there a shopcider.com API to add a Cider product to the cart?

You do not need one. "Add a Cider product to the cart" drives the real shopcider.com pages in a browser, so it works whether or not shopcider.com offers an API for this.

### What information do I need to provide?

Required: product, sku_id. Optional: quantity, style_id.

### What does it return?

It returns name, size, color, sku_id, cart_id, style_id, product_id, quantity_added, quantity_in_cart.

### Do I need to be logged in to shopcider.com?

No. It only uses pages of shopcider.com that are reachable without signing in.

### Does it change anything on shopcider.com, or only read data?

It makes changes on shopcider.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shopcider.com/add_to_cart
