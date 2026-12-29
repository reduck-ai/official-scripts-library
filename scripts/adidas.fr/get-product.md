# Get adidas.fr product

Automatically get adidas.fr product on adidas.fr. Get one product of the adidas French store (adidas.fr) by its article number or product link, with an optional French postcode to deliver to: name, brand line, category, color, gender, sports, price, original price and the lowest price of the last 30 days in euros, the notes shown under the price and the coupon they offer (null when none), description and highlights, breadcrumbs, badges, rating, review count, images, the stock status, each size with its SKU, GTIN, stock status and stock count, and the other colors with their prices. With a postcode, also the delivery options with their dates, the place they are for and the closest store, all for the first size in stock. The stock fields are null when adidas did not load the stock of the product. An unknown article number is refused with an error.

- Site: adidas.fr
- Address: `reduck/adidas.fr/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adidas.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adidas.fr/get-product
```

## Input

- `product` (string, required): adidas article number (for example IF6490, the product_id of Search adidas.fr products) or an adidas.fr product link.
- `zipCode` (string, optional): French postcode to deliver to (for example 75001), as the product page's delivery picker takes it. Without it, the page names no place and gives no delivery date.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Current price in euros.
- `sizes` (array, required)
- `coupon` (string | null, required): The offer the page's promotion notes make to pay less than the price, in their words. Null when the page shows none, as when its only note says that promotions do not apply.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, as the page shows it. Null when the page shows none, as for a sold-out product.
- `currency` (string | null, required): EUR.
- `delivery` (string | null, required): The first delivery line of the page for the postcode, in its words, for example Livraison au 75001 dès le : mer., 30 déc. - Livraison express. Null without a postcode, or for a sold-out product.
- `ships_to` (string | null, required): The postcode the page names for its delivery. Null when it names none: without a postcode, or for a sold-out product.
- `condition` (string | null, required): Null: adidas states no condition. It sells new items.
- `product_id` (string, required)
- `availability` (string | null, required): The page's stock line for a sold-out product (Rupture de stock), else its first delivery line for the postcode, else its closest-store line. Null for a product in stock without a postcode: the page then shows no such line, and availability_status and the sizes give the stock.
- `review_count` (integer | null, required): The count shown beside the rating.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `color_variations` (array, required)
- `brand` (string | null, optional): adidas brand line, for example Originals or Performance.
- `color` (string | null, optional)
- `badges` (array, optional)
- `gender` (string | null, optional): adidas gender code: M, W, U (unisex) or K (kids).
- `sports` (array, optional)
- `callouts` (array, optional): The notes the page shows under the price, in its words, for example Réductions et promotions non applicables à ce produit.
- `category` (string | null, optional)
- `subtitle` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): Original price in euros when the product is reduced, else null.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `model_number` (string | null, optional)
- `delivery_size` (string | null, optional): The size the delivery and store lines are for: the first size in stock, as the page gives them for one size only.
- `delivery_options` (array, optional): Each delivery the page offers for the postcode, with its date, in its words. Empty without a postcode.
- `discount_percent` (number | null, optional)
- `last_lowest_price` (number | null, optional): The lowest price of the last 30 days that the page shows beside a reduced price, else null.
- `max_order_quantity` (integer | null, optional)
- `store_availability` (string | null, optional): What the page says of the size in the stores near the postcode, in its words, for example Disponible ici : adidas Store Lyon 2,9 km · Ferme à 20:00, or Pas disponible dans un magasin à proximité. Null when the page shows none, or without a postcode.
- `availability_status` (string | null, optional): Stock status of the product as adidas gives it, for example IN_STOCK.
- `recommendation_percent` (number | null, optional)

## FAQ

### What does "Get adidas.fr product" do?

Get one product of the adidas French store (adidas.fr) by its article number or product link, with an optional French postcode to deliver to: name, brand line, category, color, gender, sports, price, original price and the lowest price of the last 30 days in euros, the notes shown under the price and the coupon they offer (null when none), description and highlights, breadcrumbs, badges, rating, review count, images, the stock status, each size with its SKU, GTIN, stock status and stock count, and the other colors with their prices. With a postcode, also the delivery options with their dates, the place they are for and the closest store, all for the first size in stock. The stock fields are null when adidas did not load the stock of the product. An unknown article number is refused with an error.

### How do I automatically get adidas.fr product on adidas.fr?

Ask an AI agent connected to Reduck to run reduck/adidas.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.fr/get-product

### Is there a adidas.fr API to get adidas.fr product?

You do not need one. "Get adidas.fr product" drives the real adidas.fr pages in a browser, so it works whether or not adidas.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, sizes, badges, coupon, gender, images, rating, sports, callouts, category, currency, delivery, ships_to, subtitle, condition, highlights, list_price, product_id, breadcrumbs, description, availability, model_number, review_count, delivery_size, shipping_price, color_variations, delivery_options, discount_percent, last_lowest_price, max_order_quantity, store_availability, availability_status, recommendation_percent.

### Do I need to be logged in to adidas.fr?

No. It only uses pages of adidas.fr that are reachable without signing in.

### Does it change anything on adidas.fr, or only read data?

It only reads. It looks things up on adidas.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adidas.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adidas.fr/get-product
