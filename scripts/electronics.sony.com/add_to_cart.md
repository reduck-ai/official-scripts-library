# Add a product to the Sony Electronics US cart

Automatically add a product to the Sony Electronics US cart on electronics.sony.com. Put one product of Sony Electronics' US store (electronics.sony.com) in the cart of the browser, without signing in. Give the product's URL or its product code (for example wh1000xm6-b): each colour or size has its own code, as get-product lists in its options. The quantity goes from 1 to the most the store lets a shopper take of that product (often 5); a larger one is refused and the limit is named. The store adds each request as a new line of the cart. Returns the line added (its number, product, quantity and price), the store's status for the add, and the cart after it: its number, item count, subtotal and total. A product the store does not sell now (out of stock, coming soon) and an unknown product code are refused.

- Site: electronics.sony.com
- Address: `reduck/electronics.sony.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronics.sony.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/add_to_cart
```

## Input

- `id` (string, optional): The product code of the colour or size to add, for example wh1000xm6-b (the id of search-products or of an option of get-product). Give url or id.
- `url` (string, optional): The product page, for example https://electronics.sony.com/audio/headphones/headband/p/wh1000xm6-b.
- `quantity` (integer, optional): How many to add, from 1 to the store's limit for the product.

## Output

- `cart` (object, required)
- `entry` (object, required)
- `status` (string, required): The store's status for the add, for example success.
- `product_id` (string, required): The code of the product added.
- `quantity_added` (integer, required)

## FAQ

### What does "Add a product to the Sony Electronics US cart" do?

Put one product of Sony Electronics' US store (electronics.sony.com) in the cart of the browser, without signing in. Give the product's URL or its product code (for example wh1000xm6-b): each colour or size has its own code, as get-product lists in its options. The quantity goes from 1 to the most the store lets a shopper take of that product (often 5); a larger one is refused and the limit is named. The store adds each request as a new line of the cart. Returns the line added (its number, product, quantity and price), the store's status for the add, and the cart after it: its number, item count, subtotal and total. A product the store does not sell now (out of stock, coming soon) and an unknown product code are refused.

### How do I automatically add a product to the Sony Electronics US cart on electronics.sony.com?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/add_to_cart

### Is there a electronics.sony.com API to add a product to the Sony Electronics US cart?

You do not need one. "Add a product to the Sony Electronics US cart" drives the real electronics.sony.com pages in a browser, so it works whether or not electronics.sony.com offers an API for this.

### What information do I need to provide?

Optional: id, url, quantity.

### What does it return?

It returns cart, entry, status, product_id, quantity_added.

### Do I need to be logged in to electronics.sony.com?

No. It only uses pages of electronics.sony.com that are reachable without signing in.

### Does it change anything on electronics.sony.com, or only read data?

It makes changes on electronics.sony.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronics.sony.com/add_to_cart
