# Get Bricomarche product

Automatically get Bricomarche product on bricomarche.pl. Read one product of Bricomarché Poland (bricomarche.pl) from its URL: name, price and struck-through price in PLN, the lower price for members of its card programme (coupon) when the page shows one, pictures of its gallery, online and in-store availability lines as the page writes them, the pickup line, the free delivery label, loyalty points, rating, review count and the reviews on the page, labels, brand, category path and its attributes (brand, power, size…). A link to a product that no longer exists fails with a not_found error. Prices are the site's national online prices: the site sets no delivery place, and the page gives a delivery price only when delivery is free.

- Site: bricomarche.pl
- Address: `reduck/bricomarche.pl/get-product`
- Updated: 2026-12-27 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricomarche.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/get-product
```

## Input

- `url` (string, required): The product's page on bricomarche.pl, as Search Bricomarche products gives it (https://www.bricomarche.pl/wiertarka-udarowa-gsb-13-re-professional), or its path.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in PLN, without the coupon.
- `coupon` (string | null, required): The lower price the page shows for members of the shop's card programme, with its condition, in the page's words. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery label of the page ("Darmowa dostawa"), null when none.
- `ships_to` (null, required): Null: the page names no delivery place.
- `condition` (null, required): Null: the page states no condition.
- `availability` (string | null, required): The online order line ("Dostępny"), else the in-store line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free. Null when it shows no delivery price.
- `unit` (string | null, optional): The unit the price is for ("/ szt.").
- `brand` (string | null, optional)
- `badges` (array, optional): The labels beside the name and on the picture ("Okazja online", "Wyprzedaż online").
- `pickup` (string | null, optional): The pickup line ("Odbiór w sklepie lub Bricomacie za 0 zł").
- `reviews` (array, optional)
- `attributes` (array, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-through price the page shows, null when none.
- `loyalty_points` (number | null, optional): The points the shop's loyalty programme gives for the purchase, which do not lower its price. Null when the page shows none.
- `loyalty_condition` (string | null, optional): The condition to get the points, in the page's words.
- `store_availability` (string | null, optional): The line under "W sklepie" ("Dostępny w 137 z 237 sklepów").
- `online_availability` (string | null, optional): The line under "Zamówienie online".

## FAQ

### What does "Get Bricomarche product" do?

Read one product of Bricomarché Poland (bricomarche.pl) from its URL: name, price and struck-through price in PLN, the lower price for members of its card programme (coupon) when the page shows one, pictures of its gallery, online and in-store availability lines as the page writes them, the pickup line, the free delivery label, loyalty points, rating, review count and the reviews on the page, labels, brand, category path and its attributes (brand, power, size…). A link to a product that no longer exists fails with a not_found error. Prices are the site's national online prices: the site sets no delivery place, and the page gives a delivery price only when delivery is free.

### How do I automatically get Bricomarche product on bricomarche.pl?

Ask an AI agent connected to Reduck to run reduck/bricomarche.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/get-product

### Is there a bricomarche.pl API to get Bricomarche product?

You do not need one. "Get Bricomarche product" drives the real bricomarche.pl pages in a browser, so it works whether or not bricomarche.pl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, unit, brand, price, badges, coupon, images, pickup, rating, reviews, currency, delivery, ships_to, condition, attributes, categories, list_price, availability, review_count, loyalty_points, shipping_price, loyalty_condition, store_availability, online_availability.

### Do I need to be logged in to bricomarche.pl?

No. It only uses pages of bricomarche.pl that are reachable without signing in.

### Does it change anything on bricomarche.pl, or only read data?

It only reads. It looks things up on bricomarche.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricomarche.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricomarche.pl/get-product
