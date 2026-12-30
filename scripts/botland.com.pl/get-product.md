# Get Botland product

Automatically get Botland product on botland.com.pl. Read one product of Botland (botland.com.pl), a Polish shop for electronics, robotics and 3D printing, from its product id or its link, as Search Botland products returns them. Returns name, brand, article number, EAN, price in zloty (PLN) with VAT and without, the price before a discount, the lowest price of the last 30 days and the end of the promotion when shown, pictures, the stock and dispatch line, the delivery options with their prices, rating, review count, the breakdown of the ratings and the 20 newest reviews, badges, versions (for example memory size) and bundles with their price, category path, description and specifications. coupon gives the discount for buying several when the product has one, in the shop's words, and quantity_discounts gives its steps; price is the price of one. shipping_price and delivery are those of the first delivery option listed, 0 when the shop sends the product for free; the shop's prices are for delivery in Poland. An outlet product gives the state of the item in condition. A withdrawn product has no price, and says so in availability. An unknown id, or a link that opens another product, is refused. Texts are in Polish.

- Site: botland.com.pl
- Address: `reduck/botland.com.pl/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/botland.com.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/get-product
```

## Input

- `product` (string, required): The product id (product_id of Search Botland products, for example 23925) or the link of the product page.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay for one, VAT included. It never includes the coupon. Null for a withdrawn product.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words. The shop's offer is a discount for buying several, for example "Kup więcej - zapłać mniej: od 5 szt. −5% 23,65 zł/szt.; od 10 szt. −10% 22,41 zł/szt.". Null when the page shows none.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option listed, with its price and time, for example "GLS Automaty od 8,99 zł · Dostawa 24h".
- `ships_to` (string | null, required): The country the delivery tab names: "Polska".
- `condition` (string | null, required): For an outlet product, the state of the item as the page describes it, else its Outlet badge. Null for a new product.
- `list_price` (number | null, required): The struck-through price before the discount. Null when the page shows none.
- `product_id` (string, required)
- `availability` (string | null, required): The stock and dispatch line, for example "Dostępny wysyłka w poniedziałek" or "Chwilowo niedostępny".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the first delivery option listed, 0 when the shop sends this product for free. The page writes it as a price from ("od 8,99 zł").
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `bundles` (array, optional): The choices of the page's bundle picker. Empty when it has none.
- `reviews` (array | null, optional): The 20 newest reviews. Null when they did not load.
- `versions` (array | null, optional): The other versions of the product, each a product of its own. Null when they did not load.
- `net_price` (number | null, optional): The price without VAT.
- `reference` (string | null, optional): The shop's article number (Indeks).
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `specifications` (array, optional)
- `delivery_options` (array, optional)
- `rating_breakdown` (object | null, optional): Number of reviews for each number of stars, 1 to 5.
- `promotion_ends_at` (string | null, optional): The end of the countdown the page shows, ISO 8601 in UTC. Null when there is none.
- `short_description` (string | null, optional)
- `quantity_discounts` (array, optional): The steps of coupon, as values. Empty when the page shows none.
- `lowest_price_30_days` (number | null, optional): The lowest price of the 30 days before the discount, shown on a reduced product.

## FAQ

### What does "Get Botland product" do?

Read one product of Botland (botland.com.pl), a Polish shop for electronics, robotics and 3D printing, from its product id or its link, as Search Botland products returns them. Returns name, brand, article number, EAN, price in zloty (PLN) with VAT and without, the price before a discount, the lowest price of the last 30 days and the end of the promotion when shown, pictures, the stock and dispatch line, the delivery options with their prices, rating, review count, the breakdown of the ratings and the 20 newest reviews, badges, versions (for example memory size) and bundles with their price, category path, description and specifications. coupon gives the discount for buying several when the product has one, in the shop's words, and quantity_discounts gives its steps; price is the price of one. shipping_price and delivery are those of the first delivery option listed, 0 when the shop sends the product for free; the shop's prices are for delivery in Poland. An outlet product gives the state of the item in condition. A withdrawn product has no price, and says so in availability. An unknown id, or a link that opens another product, is refused. Texts are in Polish.

### How do I automatically get Botland product on botland.com.pl?

Ask an AI agent connected to Reduck to run reduck/botland.com.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/get-product

### Is there a botland.com.pl API to get Botland product?

You do not need one. "Get Botland product" drives the real botland.com.pl pages in a browser, so it works whether or not botland.com.pl offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, badges, coupon, images, rating, bundles, reviews, currency, delivery, ships_to, versions, condition, net_price, reference, breadcrumb, list_price, product_id, description, availability, review_count, shipping_price, specifications, delivery_options, rating_breakdown, promotion_ends_at, short_description, quantity_discounts, lowest_price_30_days.

### Do I need to be logged in to botland.com.pl?

No. It only uses pages of botland.com.pl that are reachable without signing in.

### Does it change anything on botland.com.pl, or only read data?

It only reads. It looks things up on botland.com.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/botland.com.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/botland.com.pl/get-product
