# Get Kohl's product

Automatically get Kohl's product on kohls.com. Get the details of a Kohl's product: prices in US dollars, stock, rating and every color and size.

- Site: kohls.com
- Address: `reduck/kohls.com/get-product`
- Updated: 2026-12-20 (v8)
- Author: Reduck AI (reduck)

## About

Give the product link, as the Search Kohl's products script gives it. You get the name, brand, current, regular and offer prices, reviews, return policy, description and image. For each color and size you get the availability, the most you can order and the prices. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kohls.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kohls.com/get-product
```

## Input

- `url` (string, required): The product's link as Search Kohl's products returns it (https://www.kohls.com/product/prd-<id>/<name>.jsp).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `skus` (array, required)
- `currency` (string | null, required): ISO 4217 code of the currency of the prices: always USD.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows first: the lowest current price over the product's variants (sale, or regular when not on sale).
- `images` (array, optional): Every picture of the product's gallery, main one first, then the alternate and lifestyle views, at 700 by 700 pixels.
- `rating` (number | null, optional)
- `status` (string | null, optional): Product status as Kohl's states it, e.g. In Stock.
- `delivery` (string | null, optional): The Shipping box's line, e.g. Arrives Thu, Dec 17 - Mon, Dec 21, Free With a $49 Total Purchase. Null when the item is not in stock.
- `ships_to` (string | null, optional): Always null: the Shipping box names no place, its estimate is one promise for the United States.
- `condition` (string | null, optional): Always null: Kohl's shows no condition (it sells new items).
- `your_price` (number | null, optional): The lower price Kohl's shows after its automatic offer, when it shows one.
- `availability` (string | null, optional): The stock of the preselected variant when it is not in stock (e.g. Out of Stock), else the delivery estimate of the page's Shipping box (e.g. Arrives Thu, Dec 17 - Mon, Dec 21).
- `review_count` (integer | null, optional)
- `selected_sku` (string | null, optional)
- `regular_price` (number | null, optional)
- `return_policy` (string | null, optional)
- `shipping_price` (number | null, optional): Always null: Kohl's states free shipping only above a basket total, a condition.
- `description_html` (string | null, optional)

## FAQ

### What does "Get Kohl's product" do?

Read one Kohls.com product by its link: name, brand, stock status, current, regular and offer prices in US dollars, rating, review count, return policy, description, every picture, the preselected SKU, every SKU with its color, size, availability, the most that can be ordered and its prices, and the page's shipping line (delivery dates and the free-shipping minimum). Takes the link Search Kohl's products returns.

### How do I automatically get Kohl's product on kohls.com?

Ask an AI agent connected to Reduck to run reduck/kohls.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kohls.com/get-product

### Is there a kohls.com API to get Kohl's product?

You do not need one. "Get Kohl's product" drives the real kohls.com pages in a browser, so it works whether or not kohls.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, skus, brand, price, images, rating, status, currency, delivery, ships_to, condition, your_price, availability, review_count, selected_sku, regular_price, return_policy, shipping_price, description_html.

### Do I need to be logged in to kohls.com?

No. It only uses pages of kohls.com that are reachable without signing in.

### Does it change anything on kohls.com, or only read data?

It only reads. It looks things up on kohls.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kohls.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kohls.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kohls.com/get-product
