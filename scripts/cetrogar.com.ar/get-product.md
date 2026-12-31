# Get Cetrogar product

Automatically get Cetrogar product on cetrogar.com.ar. Read one product of Cetrogar (cetrogar.com.ar), the Argentine store of appliances, electronics, furniture and tools, from its link or its id: name, brand, store code, barcode, price in Argentine pesos, the struck-through price and discount, the coupon (the discount for a way to pay, such as a bank transfer, that the picture announces and the price does not include), the price without national taxes, pictures, seller, stock, category path, description, technical data, and the home delivery options with their time and price. With a four-digit Argentine postcode (zipCode), prices and delivery are those of that place; without one, those of the store's default place, named in ships_to. A postcode the store does not serve is refused with cause "place_not_served". A product out of stock has a null price and "Sin stock" in availability; it can be read from its link only. The installment plans of each bank are not returned. The store shows no ratings or reviews. An unknown link or id fails with cause "not_found".

- Site: cetrogar.com.ar
- Address: `reduck/cetrogar.com.ar/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cetrogar.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/get-product
```

## Input

- `id` (string, optional): The product id, as Search Cetrogar products returns it. Give url or id.
- `url` (string, optional): The product page on www.cetrogar.com.ar, as Search Cetrogar products returns it. Give url or id.
- `zipCode` (string, optional): Argentine postcode, four digits ("5000"). Omit for the store's default place.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without the coupon. Null when the product is out of stock.
- `coupon` (string | null, required): What to do to pay less than the price, and what it saves, in the words of the badge on the picture ("PAGANDO CON TRANSFERENCIA 15% OFF"). Null when the page shows none, or the product is out of stock.
- `images` (array, required)
- `rating` (number | null, required): Null: the store shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option, with its time and price.
- `ships_to` (string | null, required): The place the store's header names ("5000, Córdoba").
- `condition` (string | null, required): Null: the store states none.
- `availability` (string | null, required): "Sin stock", else the first delivery option and its time, else the store pickup line.
- `review_count` (integer | null, required): Null: the store shows no reviews.
- `shipping_price` (number | null, required): The price of the first delivery option. Null when the page offers no home delivery to the place.
- `sku` (string | null, optional): The store's own code, as the page writes it ("LB4080").
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional): The name after "Ofrecido por".
- `category` (string | null, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `description` (string | null, optional)
- `discount_label` (string | null, optional)
- `delivery_options` (array, optional)
- `price_without_taxes` (number | null, optional)

## FAQ

### What does "Get Cetrogar product" do?

Read one product of Cetrogar (cetrogar.com.ar), the Argentine store of appliances, electronics, furniture and tools, from its link or its id: name, brand, store code, barcode, price in Argentine pesos, the struck-through price and discount, the coupon (the discount for a way to pay, such as a bank transfer, that the picture announces and the price does not include), the price without national taxes, pictures, seller, stock, category path, description, technical data, and the home delivery options with their time and price. With a four-digit Argentine postcode (zipCode), prices and delivery are those of that place; without one, those of the store's default place, named in ships_to. A postcode the store does not serve is refused with cause "place_not_served". A product out of stock has a null price and "Sin stock" in availability; it can be read from its link only. The installment plans of each bank are not returned. The store shows no ratings or reviews. An unknown link or id fails with cause "not_found".

### How do I automatically get Cetrogar product on cetrogar.com.ar?

Ask an AI agent connected to Reduck to run reduck/cetrogar.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/get-product

### Is there a cetrogar.com.ar API to get Cetrogar product?

You do not need one. "Get Cetrogar product" drives the real cetrogar.com.ar pages in a browser, so it works whether or not cetrogar.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, coupon, images, rating, seller, category, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, description, availability, review_count, discount_label, shipping_price, delivery_options, price_without_taxes.

### Do I need to be logged in to cetrogar.com.ar?

No. It only uses pages of cetrogar.com.ar that are reachable without signing in.

### Does it change anything on cetrogar.com.ar, or only read data?

It only reads. It looks things up on cetrogar.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cetrogar.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cetrogar.com.ar/get-product
