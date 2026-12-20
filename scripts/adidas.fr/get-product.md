# Get adidas.fr product

Automatically get adidas.fr product on adidas.fr. Get one product of the adidas French store (adidas.fr) by its article number or product link: name, brand line, category, color, gender, sports, price, original price and the lowest price of the last 30 days in euros, description and highlights, breadcrumbs, badges, rating, review count, images, the stock status, each size with its SKU, GTIN, stock status and stock count, and the other colors with their prices. The stock fields are null when adidas did not load the stock of the product. An unknown article number is refused with an error.

- Site: adidas.fr
- Address: `reduck/adidas.fr/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adidas.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adidas.fr/get-product
```

## Input

- `product` (string, required): adidas article number (for example IF6490, the product_id of Search adidas.fr products) or an adidas.fr product link.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Current price in euros.
- `sizes` (array, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `currency` (string | null, required): EUR.
- `delivery` (string | null, required): Null: the page shows no delivery line until a postcode is given.
- `condition` (string | null, required): Null: adidas states no condition. It sells new items.
- `product_id` (string, required)
- `availability` (string | null, required): Null: the page shows no stock or delivery line until a postcode is given. availability_status and the sizes give the stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `color_variations` (array, required)
- `brand` (string | null, optional): adidas brand line, for example Originals or Performance.
- `color` (string | null, optional)
- `badges` (array, optional)
- `gender` (string | null, optional): adidas gender code: M, W, U (unisex) or K (kids).
- `sports` (array, optional)
- `category` (string | null, optional)
- `subtitle` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): Original price in euros when the product is reduced, else null.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `model_number` (string | null, optional)
- `discount_percent` (number | null, optional)
- `last_lowest_price` (number | null, optional): The lowest price of the last 30 days that the page shows beside a reduced price, else null.
- `max_order_quantity` (integer | null, optional)
- `availability_status` (string | null, optional): Stock status of the product as adidas gives it, for example IN_STOCK.
- `recommendation_percent` (number | null, optional)

## FAQ

### What does "Get adidas.fr product" do?

Get one product of the adidas French store (adidas.fr) by its article number or product link: name, brand line, category, color, gender, sports, price, original price and the lowest price of the last 30 days in euros, description and highlights, breadcrumbs, badges, rating, review count, images, the stock status, each size with its SKU, GTIN, stock status and stock count, and the other colors with their prices. The stock fields are null when adidas did not load the stock of the product. An unknown article number is refused with an error.

### How do I automatically get adidas.fr product on adidas.fr?

Ask an AI agent connected to Reduck to run reduck/adidas.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.fr/get-product

### Is there a adidas.fr API to get adidas.fr product?

You do not need one. "Get adidas.fr product" drives the real adidas.fr pages in a browser, so it works whether or not adidas.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, color, price, sizes, badges, gender, images, rating, sports, category, currency, delivery, subtitle, condition, highlights, list_price, product_id, breadcrumbs, description, availability, model_number, review_count, shipping_price, color_variations, discount_percent, last_lowest_price, max_order_quantity, availability_status, recommendation_percent.

### Do I need to be logged in to adidas.fr?

No. It only uses pages of adidas.fr that are reachable without signing in.

### Does it change anything on adidas.fr, or only read data?

It only reads. It looks things up on adidas.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adidas.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adidas.fr/get-product
