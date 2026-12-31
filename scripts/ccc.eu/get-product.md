# Get CCC product

Automatically get CCC product on ccc.eu. Read one product of CCC (ccc.eu) from its URL or its 13-digit code: name, brand, colour, price and currency, first price and lowest price of the last 30 days when it is reduced, badges and their conditions, pictures, sizes with their stock online and in stores, other colours, delivery time and price, delivery options, description, attributes, size table, rating, review count and the latest reviews (25 at most, so fewer than review_count on a popular product). shipping_price is the price of the first delivery option, paid online, for a shopper who is not a club member and orders only this product: it is 0 once the price reaches the shop's free delivery threshold. country chooses the national shop, by default that of the URL, else Poland: with a URL of another shop, the same product is looked up in the shop of that country. Only the Polish shop shows ratings, reviews and delivery on its product pages: they are null or empty for the others. A product that the shop no longer sells is refused.

- Site: ccc.eu
- Address: `reduck/ccc.eu/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ccc.eu/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ccc.eu/get-product
```

## Input

- `product` (string, required): The URL of the product (https://ccc.eu/pl/pl/p/…), or its 13-digit code, the id of a search result.
- `country` (string, optional): The country to deliver to, which chooses the national shop: PL, CZ, RO, HU, SK, BG, HR, SI, RS or UA. By default the shop of the URL, else Poland.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The discount in the cart and its condition, as the box under the price writes it ("Ten produkt kupisz z rabatem -40% przy zakupie min. 2 dowolnych produktów…"): price is before it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Out of 5. Null when nobody rated it, and in the shops other than the Polish one, which show none.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery lines of the page: the time, then the price and its thresholds. Null when the page shows none.
- `ships_to` (string | null, required): The country of the shop, as the country picker of the site names it.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The delivery time line of the page. Null when the page shows none. sizes gives the stock of each size.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery adds to price, in currency, for an order of this product alone by a shopper who is not a club member. Null when the page shows no delivery price, as in the shops other than the Polish one.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `reviews` (array, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The price before any reduction. Null when the product is not reduced.
- `size_table` (array, optional)
- `description` (string | null, optional)
- `available_online` (boolean, optional)
- `delivery_options` (array, optional)
- `discount_percent` (number | null, optional)
- `available_in_stores` (boolean, optional)
- `lowest_price_30_days` (number | null, optional): The lowest price of the 30 days before the reduction. Null when the product is not reduced.

## FAQ

### What does "Get CCC product" do?

Read one product of CCC (ccc.eu) from its URL or its 13-digit code: name, brand, colour, price and currency, first price and lowest price of the last 30 days when it is reduced, badges and their conditions, pictures, sizes with their stock online and in stores, other colours, delivery time and price, delivery options, description, attributes, size table, rating, review count and the latest reviews (25 at most, so fewer than review_count on a popular product). shipping_price is the price of the first delivery option, paid online, for a shopper who is not a club member and orders only this product: it is 0 once the price reaches the shop's free delivery threshold. country chooses the national shop, by default that of the URL, else Poland: with a URL of another shop, the same product is looked up in the shop of that country. Only the Polish shop shows ratings, reviews and delivery on its product pages: they are null or empty for the others. A product that the shop no longer sells is refused.

### How do I automatically get CCC product on ccc.eu?

Ask an AI agent connected to Reduck to run reduck/ccc.eu/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ccc.eu/get-product

### Is there a ccc.eu API to get CCC product?

You do not need one. "Get CCC product" drives the real ccc.eu pages in a browser, so it works whether or not ccc.eu offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, images, rating, reviews, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, size_table, description, availability, review_count, shipping_price, available_online, delivery_options, discount_percent, available_in_stores, lowest_price_30_days.

### Do I need to be logged in to ccc.eu?

No. It only uses pages of ccc.eu that are reachable without signing in.

### Does it change anything on ccc.eu, or only read data?

It only reads. It looks things up on ccc.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ccc.eu/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ccc.eu/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ccc.eu/get-product
