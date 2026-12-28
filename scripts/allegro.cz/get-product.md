# Get Allegro.cz product

Automatically get Allegro.cz product on allegro.cz. Fetch one Allegro Czechia (allegro.cz) offer by its offer number (the product_id of Search Allegro.cz products) or by its allegro.cz link. Returns name, price, coupon (the text of the coupon shown beside the price, null when there is none; price is without it), list_price, currency, rating, rating_count, review_count, availability, condition, stock_status, available_quantity, brand, gtin, seller (login, id, super seller, positive feedback), catalog_product_id, category_path, images, parameters, description, delivery (the delivery line beside the price, in Czech, with its date, cost and condition), shipping_price (the delivery cost that line gives first, 0 when free) and ships_to (the delivery country: Allegro.cz delivers to Czechia only). Prices are in Czech koruna (CZK); list_price is the struck-through reference price Allegro shows next to a discount. Text is in Czech. An unknown or ended offer fails with an error that says so.

- Site: allegro.cz
- Address: `reduck/allegro.cz/get-product`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allegro.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allegro.cz/get-product
```

## Input

- `product` (string, required): The Allegro offer number (for example 18032338182, the product_id of Search Allegro.cz products), or an allegro.cz offer link, or a product link that carries offerId.

## Output

- `url` (string, required)
- `name` (string, required)
- `images` (array, required)
- `product_id` (string, required): Allegro offer number.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price without the coupon.
- `coupon` (string | null, optional): The coupon the page shows beside the price, in Czech: what to do to pay less than price, and what it saves. Null when the page shows none.
- `rating` (number | null, optional): Average product rating out of 5.
- `seller` (object | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The page's delivery line beside the price, in Czech.
- `ships_to` (string | null, optional): The delivery country the page's delivery panel names, in Czech (Česko).
- `condition` (string | null, optional): The condition the page shows (Stav), e.g. nové.
- `list_price` (number | null, optional): Struck-through reference price, null when none.
- `parameters` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The page's delivery line when the offer can be bought (the page shows no stock line), else its schema.org availability.
- `rating_count` (integer | null, optional)
- `review_count` (integer | null, optional): Number of ratings with a written review.
- `stock_status` (string | null, optional): schema.org availability, for example InStock or OutOfStock.
- `category_path` (array, optional)
- `shipping_price` (number | null, optional): The first delivery price of the delivery line (the one with no condition); 0 when the page says delivery is free.
- `available_quantity` (integer | null, optional)
- `catalog_product_id` (string | null, optional)

## FAQ

### What does "Get Allegro.cz product" do?

Fetch one Allegro Czechia (allegro.cz) offer by its offer number (the product_id of Search Allegro.cz products) or by its allegro.cz link. Returns name, price, coupon (the text of the coupon shown beside the price, null when there is none; price is without it), list_price, currency, rating, rating_count, review_count, availability, condition, stock_status, available_quantity, brand, gtin, seller (login, id, super seller, positive feedback), catalog_product_id, category_path, images, parameters, description, delivery (the delivery line beside the price, in Czech, with its date, cost and condition), shipping_price (the delivery cost that line gives first, 0 when free) and ships_to (the delivery country: Allegro.cz delivers to Czechia only). Prices are in Czech koruna (CZK); list_price is the struck-through reference price Allegro shows next to a discount. Text is in Czech. An unknown or ended offer fails with an error that says so.

### How do I automatically get Allegro.cz product on allegro.cz?

Ask an AI agent connected to Reduck to run reduck/allegro.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.cz/get-product

### Is there a allegro.cz API to get Allegro.cz product?

You do not need one. "Get Allegro.cz product" drives the real allegro.cz pages in a browser, so it works whether or not allegro.cz offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, gtin, name, brand, price, coupon, images, rating, seller, currency, delivery, ships_to, condition, list_price, parameters, product_id, description, availability, rating_count, review_count, stock_status, category_path, shipping_price, available_quantity, catalog_product_id.

### Do I need to be logged in to allegro.cz?

No. It only uses pages of allegro.cz that are reachable without signing in.

### Does it change anything on allegro.cz, or only read data?

It only reads. It looks things up on allegro.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allegro.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allegro.cz/get-product
