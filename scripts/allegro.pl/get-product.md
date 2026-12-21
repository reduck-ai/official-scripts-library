# Get Allegro product

Automatically get Allegro product on allegro.pl. Get one Allegro offer with its price in zloty, seller, condition, stock, parameters and description.

- Site: allegro.pl
- Address: `reduck/allegro.pl/get-product`
- Updated: 2026-12-20 (v6)
- Author: Reduck AI (reduck)

## About

Give the offer number from Search Allegro products, or an allegro.pl link. The text is in Polish. An unknown or ended offer fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allegro.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allegro.pl/get-product
```

## Input

- `product` (string, required): The Allegro offer number (for example 18931411486, the product_id of Search Allegro products), or an allegro.pl offer link, or a product link that carries offerId.
- `country` (string, optional): A country code (CZ, SK, AT…) for delivery to another country than Poland, as the offer's delivery country picker offers it. The offer's delivery line and delivery price are then for that country. An offer that does not deliver there fails with an error that lists the countries it delivers to.

## Output

- `url` (string, required)
- `name` (string, required)
- `product_id` (string, required): Allegro offer number.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in zloty.
- `images` (array, optional)
- `rating` (number | null, optional): Average product rating out of 5.
- `seller` (object | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The page's delivery line beside the price, in Polish, with its date, cost and condition. With country: the first delivery option the delivery panel lists for that country (its name, time and price).
- `ships_to` (string | null, optional): The delivery country the offer's delivery panel shows, in Polish (Polska, Czechy).
- `condition` (string | null, optional): schema.org condition, for example NewCondition or UsedCondition.
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): Struck-through reference price in zloty, null when none.
- `parameters` (array, optional): The offer's parameters (condition, brand, model, and so on), as Allegro lists them.
- `description` (string | null, optional): The seller's description as plain text.
- `availability` (string | null, optional): schema.org availability, for example InStock or OutOfStock.
- `rating_count` (integer | null, optional)
- `review_count` (integer | null, optional): Number of ratings with a written review.
- `category_path` (array, optional): Category path from the top down. The ids are the ones Search Allegro products takes as category_id.
- `shipping_price` (number | null, optional): What delivery adds to the price, in zloty, as the page's delivery line gives it first (the price with no condition); 0 when the page says delivery is free. With country: the price of the first option for that country.
- `available_quantity` (integer | null, optional)
- `catalog_product_id` (string | null, optional): Allegro catalog product of the offer, shared by the offers of the same product.

## FAQ

### What does "Get Allegro product" do?

Fetch one Allegro (allegro.pl) offer by its offer number (the product_id of Search Allegro products) or by its allegro.pl link. Returns title, price, list_price, currency, rating, rating_count, review_count, availability, condition, available_quantity, brand, gtin, seller (login, id, super seller, positive feedback), catalog_product_id, category_path, image_url and images, parameters, description, delivery (the delivery line beside the price, in Polish, with its date, cost and condition), shipping_price (the delivery cost that line gives first, 0 when free) and ships_to. Prices are in Polish zloty (PLN); list_price is the struck-through reference price Allegro shows next to a discount. Text is in Polish. With country (a code such as CZ, SK, AT), delivery, shipping_price and ships_to are for that country, as the offer's delivery country picker shows them; an offer that does not deliver there, Germany and France included, fails with an error that lists the countries it delivers to. Without it, delivery is for Poland and ships_to is null. An unknown or ended offer fails with an error that says so.

### How do I automatically get Allegro product on allegro.pl?

Ask an AI agent connected to Reduck to run reduck/allegro.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.pl/get-product

### Is there a allegro.pl API to get Allegro product?

You do not need one. "Get Allegro product" drives the real allegro.pl pages in a browser, so it works whether or not allegro.pl offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns url, gtin, name, brand, price, images, rating, seller, currency, delivery, ships_to, condition, image_url, list_price, parameters, product_id, description, availability, rating_count, review_count, category_path, shipping_price, available_quantity, catalog_product_id.

### Do I need to be logged in to allegro.pl?

No. It only uses pages of allegro.pl that are reachable without signing in.

### Does it change anything on allegro.pl, or only read data?

It only reads. It looks things up on allegro.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allegro.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allegro.pl/get-product
