# Get a Microsoft Store US product

Automatically get a Microsoft Store US product on microsoft.com. Read one product of the Microsoft Store US by its product id (12 characters, as search-products returns it) or its link: name, brand, description, price and price before discount in USD, savings label, stock status, pictures, the configuration options (processor, colour, memory, storage) of configurable devices, and every variant (colour or configuration) with its own SKU id, price, price before discount, savings label and stock. Store product pages show no ratings or reviews.

- Site: microsoft.com
- Address: `reduck/microsoft.com/get-product`
- Updated: 2026-12-15 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microsoft.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microsoft.com/get-product
```

## Input

- `product` (string, required): Product id (e.g. 8xn59crbsqgz) or the link of a Microsoft Store US product page (/en-us/d/... or /en-us/store/configure/...).

## Output

- `id` (string, required)
- `url` (string, required)
- `images` (array, required)
- `variants` (array, required)
- `from` (boolean, optional): True when price is the lowest of several variant prices.
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price of the selected variant, or the lowest price of the product when the page selects none (configurator).
- `offers` (array, optional): The offers the page declares for search engines: each variant label, price and stock.
- `rating` (number | null, optional): Always null: store product pages show no rating.
- `heading` (string | null, optional): The heading of the page, e.g. the name with the selected colour.
- `options` (array, optional): The configuration choices of a configurable device.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery estimate line of the page, e.g. Get it as soon as December 17 to 90245 when you choose express shipping.
- `available` (boolean | null, optional): Whether the selected variant can be added to the cart.
- `condition` (string | null, optional): Always null: store product pages show no condition.
- `deal_label` (string | null, optional): The savings badge, e.g. Save $15.93 or Save up to $900.00.
- `list_price` (number | null, optional): Price before discount of the selected variant.
- `description` (string | null, optional)
- `availability` (string | null, optional): The purchase button of the selected variant as the page writes it, e.g. Add to cart or Out of stock.
- `review_count` (integer | null, optional): Always null: store product pages show no reviews.
- `shipping_price` (number | null, optional): What the store's default delivery adds to price, 0 when free. Null when the page loads no delivery cost (digital products, the configurator).

## FAQ

### What does "Get a Microsoft Store US product" do?

Read one product of the Microsoft Store US by its product id (12 characters, as search-products returns it) or its link: name, brand, description, price and price before discount in USD, savings label, stock status, pictures, the configuration options (processor, colour, memory, storage) of configurable devices, and every variant (colour or configuration) with its own SKU id, price, price before discount, savings label and stock. Store product pages show no ratings or reviews.

### How do I automatically get a Microsoft Store US product on microsoft.com?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/get-product

### Is there a microsoft.com API to get a Microsoft Store US product?

You do not need one. "Get a Microsoft Store US product" drives the real microsoft.com pages in a browser, so it works whether or not microsoft.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, from, name, brand, price, images, offers, rating, heading, options, currency, delivery, variants, available, condition, deal_label, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to microsoft.com?

No. It only uses pages of microsoft.com that are reachable without signing in.

### Does it change anything on microsoft.com, or only read data?

It only reads. It looks things up on microsoft.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microsoft.com/get-product
