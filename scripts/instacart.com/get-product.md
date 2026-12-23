# Get Instacart product

Automatically get Instacart product on instacart.com. Get the details of one Instacart product: name, brand, size, description, rating and the lowest price.

- Site: instacart.com
- Address: `reduck/instacart.com/get-product`
- Updated: 2026-12-21 (v6)
- Author: Reduck AI (reduck)

## About

Give it a product id or a product link. The price is the lowest one Instacart states across stores. To see the price in each store, use the Get Instacart product offers script. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instacart.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instacart.com/get-product
```

## Input

- `product` (string, required): An Instacart product id (e.g. "16408559") or a product link containing /products/<id>, as Search Instacart store products returns.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `currency` (string, required): The currency of price, as a code: USD.
- `productId` (string, required)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The buy box price of the store Instacart picks for this area, else the "Starting at" price.
- `store` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional): The store of the buy box.
- `details` (array, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional): The delivery postal code the page's header names ("90001"): the place of the buy box, its price and its delivery line.
- `condition` (string | null, optional): Always null: Instacart shows no item condition.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The buy box's delivery line ("Delivery by 7:15am"), or "Currently unavailable".
- `rating_count` (integer | null, optional)
- `review_count` (integer | null, optional)
- `regular_price` (number | null, optional)
- `shipping_price` (number | null, optional): Null: the page shows no delivery fee for the item, only a first-orders promotion.

## FAQ

### What does "Get Instacart product" do?

Read one Instacart.com product by product id or product link, across stores: name, brand, size, category, description and detail sections, the buy box's store, its price and delivery line ("Delivery by 7:15am"), or "Currently unavailable" and the "Starting at" price when no nearby store sells it, rating out of 5, review count and images. For each store's price, use Get Instacart product offers.

### How do I automatically get Instacart product on instacart.com?

Ask an AI agent connected to Reduck to run reduck/instacart.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instacart.com/get-product

### Is there a instacart.com API to get Instacart product?

You do not need one. "Get Instacart product" drives the real instacart.com pages in a browser, so it works whether or not instacart.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, size, brand, price, store, images, rating, seller, details, category, currency, delivery, ships_to, condition, productId, price_text, description, availability, rating_count, review_count, regular_price, shipping_price.

### Do I need to be logged in to instacart.com?

No. It only uses pages of instacart.com that are reachable without signing in.

### Does it change anything on instacart.com, or only read data?

It only reads. It looks things up on instacart.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instacart.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instacart.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instacart.com/get-product
