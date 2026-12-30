# Get Booztlet product

Automatically get Booztlet product on booztlet.com. Read one product of Booztlet, Boozt's outlet, from its URL or its id (the number at the end of its URL, which Search Booztlet products returns), in the store of its URL, else the German one (EUR), or, with country, in the store that delivers to that country: name, brand, price and struck-through price as the page shows them, the place it ships to, the discount line and badges, pictures, the selected colour and the other colours, each size with its stock, the delivery line and its price, the description, the product details, the breadcrumb, and the rating, rating count and written reviews the page shows (null when nobody rated it). Prices shown are those with Booztlet's discount switch on, its default. A product that no longer exists fails with cause "not_found", a country Booztlet does not deliver to with cause "no_delivery".

- Site: booztlet.com
- Address: `reduck/booztlet.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/booztlet.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/booztlet.com/get-product
```

## Input

- `id` (string, optional): The product id, the number after the last underscore of its URL. Used when url is not given.
- `url` (string, optional): The product's URL on booztlet.com, for example https://www.booztlet.com/de/de/jack-jones/jjipaul-jjflake-akm-542-olive-night-noos_19702455.
- `country` (string, optional): The country to deliver to, as a two-letter code, for example NL. Price, currency, stock, delivery and texts are then those of Booztlet's store for that country, also when url is of another store. Default: the store of url, else DE. DK, SE, NO, FI, NL, DE, AT, PL, IS, EE, LV, LT and CH have a store each; BE, HR, CZ, FR, GR, HU, IE, IT, LU, PT, RO, SK, SI and ES share the one named Europe.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one item without the voucher of coupon, for the size the page selects.
- `coupon` (string | null, required): Booztlet's discount voucher, on by default, in the page's words: its condition and the price with it, for example "Kaufe mindestens 2 Artikel für insgesamt 69 € oder mehr! 49.95 € mit Rabatt". Null when the product has none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated the product.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, for example "Lieferung nur €4.99 - Wir übernehmen den Rabatt - Sie übernehmen den Versand".
- `ships_to` (string | null, required): The place the page names as its delivery country, in its words, for example "Deutschland".
- `condition` (string | null, required): Null: the page states no condition (new goods).
- `availability` (string | null, required): The delivery line when a size is in stock, in the page's words; null when none is.
- `review_count` (integer | null, required): The number of ratings shown beside the rating.
- `shipping_price` (number | null, required): The delivery price of the delivery line ("Lieferung nur €4.99"). Null when the line gives none.
- `sku` (string | null, optional)
- `deal` (string | null, optional): The discount beside the price, in the page's words.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `details` (array, optional)
- `reviews` (array, optional)
- `in_stock` (boolean | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price of the price without the voucher, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `reviews_total` (integer | null, optional)
- `price_with_coupon` (number | null, optional): The red price the page draws, paid only when the voucher's condition is met.
- `rating_distribution` (object | null, optional): Ratings per star, keyed "1" to "5".

## FAQ

### What does "Get Booztlet product" do?

Read one product of Booztlet, Boozt's outlet, from its URL or its id (the number at the end of its URL, which Search Booztlet products returns), in the store of its URL, else the German one (EUR), or, with country, in the store that delivers to that country: name, brand, price and struck-through price as the page shows them, the place it ships to, the discount line and badges, pictures, the selected colour and the other colours, each size with its stock, the delivery line and its price, the description, the product details, the breadcrumb, and the rating, rating count and written reviews the page shows (null when nobody rated it). Prices shown are those with Booztlet's discount switch on, its default. A product that no longer exists fails with cause "not_found", a country Booztlet does not deliver to with cause "no_delivery".

### How do I automatically get Booztlet product on booztlet.com?

Ask an AI agent connected to Reduck to run reduck/booztlet.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booztlet.com/get-product

### Is there a booztlet.com API to get Booztlet product?

You do not need one. "Get Booztlet product" drives the real booztlet.com pages in a browser, so it works whether or not booztlet.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, sku, url, deal, name, brand, color, price, sizes, badges, colors, coupon, images, rating, details, reviews, currency, delivery, in_stock, ships_to, condition, breadcrumb, list_price, price_text, description, availability, review_count, reviews_total, shipping_price, price_with_coupon, rating_distribution.

### Do I need to be logged in to booztlet.com?

No. It only uses pages of booztlet.com that are reachable without signing in.

### Does it change anything on booztlet.com, or only read data?

It only reads. It looks things up on booztlet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/booztlet.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booztlet.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/booztlet.com/get-product
