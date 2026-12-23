# Get JD Sports Italia product

Automatically get JD Sports Italia product on jdsports.it. Get one product of JD Sports Italia (jdsports.it) from its JD Sports product id or product page link: name, brand, colour, description, category, images, price and earlier price in euros, discount, badges, stock, every size with its sku, barcode, price and whether it is available, the delivery terms, and its rating, review count and first page of reviews. An id that is not a JD Sports Italia product fails with an error that says so.

- Site: jdsports.it
- Address: `reduck/jdsports.it/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jdsports.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jdsports.it/get-product
```

## Input

- `product` (string, required): A JD Sports product id as Search JD Sports Italia products returns it, for example 19767490, or a jdsports.it product page link.

## Output

- `productId` (string, required)
- `url` (string | null, optional)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The lowest price of the sizes.
- `badges` (array, optional)
- `colour` (string | null, optional)
- `images` (array, optional)
- `onSale` (boolean | null, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `variants` (array, optional)
- `wasPrice` (number | null, optional)
- `condition` (string | null, optional)
- `outOfStock` (boolean | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `deliveryInfo` (string | null, optional): The whole delivery panel: home delivery and delivery to a store.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get JD Sports Italia product" do?

Get one product of JD Sports Italia (jdsports.it) from its JD Sports product id or product page link: name, brand, colour, description, category, images, price and earlier price in euros, discount, badges, stock, every size with its sku, barcode, price and whether it is available, the delivery terms, and its rating, review count and first page of reviews. An id that is not a JD Sports Italia product fails with an error that says so.

### How do I automatically get JD Sports Italia product on jdsports.it?

Ask an AI agent connected to Reduck to run reduck/jdsports.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jdsports.it/get-product

### Is there a jdsports.it API to get JD Sports Italia product?

You do not need one. "Get JD Sports Italia product" drives the real jdsports.it pages in a browser, so it works whether or not jdsports.it offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, badges, colour, images, onSale, rating, reviews, category, currency, delivery, discount, variants, wasPrice, condition, productId, outOfStock, description, availability, deliveryInfo, review_count, shipping_price.

### Do I need to be logged in to jdsports.it?

No. It only uses pages of jdsports.it that are reachable without signing in.

### Does it change anything on jdsports.it, or only read data?

It only reads. It looks things up on jdsports.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jdsports.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jdsports.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jdsports.it/get-product
