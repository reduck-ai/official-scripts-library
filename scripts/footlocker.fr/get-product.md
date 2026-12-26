# Get Foot Locker France product

Automatically get Foot Locker France product on footlocker.fr. Gets one product of Foot Locker France (www.footlocker.fr) from its id or its link: name, brand, style code, colour, price in EUR, price before a discount, discount and lowest price of the last 30 days when the product is reduced, stock, rating and review count, description, genders, categories, picture, its sizes (EU, UK and US) with stock and price, and every colour and size of the model. The page shows no review text. An id that Foot Locker France does not have gives an error that says so.

- Site: footlocker.fr
- Address: `reduck/footlocker.fr/get-product`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/footlocker.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/get-product
```

## Input

- `product` (string, required): The product id (the number at the end of a product link, for example 314101996404), or a footlocker.fr product link, as search-products and list_deals return them.

## Output

- `id` (string, required): The product id (SKU) of the colour shown.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price now.
- `sizes` (array, required): Each size of the colour shown.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when nobody reviewed the product.
- `currency` (string, required): The currency code (EUR).
- `delivery` (string | null, required): The delivery line of the page, in its words (Livraison standard gratuite pour les membres FLX).
- `ships_to` (string | null, required): Null: the page names no delivery place, and the shop delivers in France.
- `variants` (array, required): Each colour and size of the model.
- `condition` (string | null, required): Null: the page names no condition.
- `availability` (string | null, required): The stock line of the delivery card, in the page's words (Disponible). The page shows it only once a size is chosen: null while the shopper still has a size to choose.
- `review_count` (integer | null, required): The count of reviews that rating averages. Null when nobody reviewed the product.
- `shipping_price` (number | null, required): Null: the page shows no delivery price, only free standard delivery for FLX members.
- `brand` (string | null, optional)
- `color` (string | null, optional): The colourway, as the site names it (White-White).
- `genders` (array, optional)
- `on_sale` (boolean | null, optional): The site marks the product as a sale product.
- `model_id` (string | null, optional): The id of the model that groups the colours.
- `available` (boolean | null, optional): At least one size is in stock.
- `categories` (array, optional)
- `list_price` (number | null, optional): The price before the discount, when the price is under it; else null.
- `price_text` (string | null, optional): The price as the site writes it (€ 119,99).
- `style_code` (string | null, optional): The brand's style code (CW2288-111).
- `description` (string | null, optional): The product description, as text.
- `launch_date` (string | null, optional): The launch date of a launch product; else null.
- `new_product` (boolean | null, optional)
- `free_shipping` (boolean | null, optional)
- `primary_color` (string | null, optional): The main colour, in French (Blanc).
- `list_price_text` (string | null, optional)
- `discount_percent` (number | null, optional): The discount from the price before discount, in percent, as the site gives it.
- `lowest_price_30_days` (number | null, optional): The lowest price of the last 30 days that the site gives for a reduced product.

## FAQ

### What does "Get Foot Locker France product" do?

Gets one product of Foot Locker France (www.footlocker.fr) from its id or its link: name, brand, style code, colour, price in EUR, price before a discount, discount and lowest price of the last 30 days when the product is reduced, stock, rating and review count, description, genders, categories, picture, its sizes (EU, UK and US) with stock and price, and every colour and size of the model. The page shows no review text. An id that Foot Locker France does not have gives an error that says so.

### How do I automatically get Foot Locker France product on footlocker.fr?

Ask an AI agent connected to Reduck to run reduck/footlocker.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/get-product

### Is there a footlocker.fr API to get Foot Locker France product?

You do not need one. "Get Foot Locker France product" drives the real footlocker.fr pages in a browser, so it works whether or not footlocker.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, color, price, sizes, images, rating, genders, on_sale, currency, delivery, model_id, ships_to, variants, available, condition, categories, list_price, price_text, style_code, description, launch_date, new_product, availability, review_count, free_shipping, primary_color, shipping_price, list_price_text, discount_percent, lowest_price_30_days.

### Do I need to be logged in to footlocker.fr?

No. It only uses pages of footlocker.fr that are reachable without signing in.

### Does it change anything on footlocker.fr, or only read data?

It only reads. It looks things up on footlocker.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/footlocker.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/footlocker.fr/get-product
