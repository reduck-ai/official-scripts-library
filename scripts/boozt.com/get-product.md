# Get Boozt product

Automatically get Boozt product on boozt.com. Read one product of Boozt from its URL or its id (the number at the end of its URL, which Search Boozt products returns), in the store of its URL, else the Swiss one (CHF), or, with country, in the store that delivers to that country: name, brand, price and struck-through price as the page shows them, the place it ships to, the deal line and badges, pictures, the selected colour and the other colours, each size with its stock, the delivery line, the description, the product details, the breadcrumb, and the rating, rating count and written reviews the page shows (null when nobody rated it). Prices shown are those with Boozt's deal switch on, its default; in Switzerland the deal applies from 2 items for CHF 69 in total. A product that no longer exists fails with cause "not_found", a country Boozt does not deliver to with cause "no_delivery".

- Site: boozt.com
- Address: `reduck/boozt.com/get-product`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boozt.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boozt.com/get-product
```

## Input

- `id` (string, optional): The product id, the number after the last underscore of its URL. Used when url is not given.
- `url` (string, optional): The product's URL on boozt.com, for example https://www.boozt.com/ch/de-ch/gabor/rollingsoft-sneaker-fast-fit-_33169628.
- `country` (string, optional): The country to deliver to, as a two-letter code, for example NL. Price, currency, stock, delivery and texts are then those of Boozt's store for that country, also when url is of another store. Default: the store of url, else CH. DK, SE, NO, FI, NL, DE, AT, FR, PL, IS, EE, LV, LT and CH have a store each; BE, HR, CZ, GR, HU, IE, IT, LU, PT, RO, SK, SI and ES share the one named Europe.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first, for the size it selects.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated the product.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, for example "3-5 Werktage mit Swiss Post - Kostenloser Versand ab 69 CHF Bestellwert".
- `ships_to` (string | null, required): The place the page names as its delivery country, in its words, for example "Schweiz" or "Europe".
- `condition` (string | null, required): Null: the page states no condition (new goods).
- `availability` (string | null, required): The delivery line when a size is in stock, in the page's words; null when none is.
- `review_count` (integer | null, required): The number of ratings shown beside the rating ("9 Bewertungen").
- `shipping_price` (number | null, required): The delivery price the page gives for Iceland ("from 1.590 kr"). Null for every other country: the page only says from which order delivery is free.
- `sku` (string | null, optional)
- `deal` (string | null, optional): The discount beside the price, in the page's words, for example "-20% Deal".
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `details` (array, optional)
- `reviews` (array, optional)
- `in_stock` (boolean | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional): The price line as the page writes it, for example "CHF 95.40 CHF 159 -40% Deal".
- `description` (string | null, optional)
- `reviews_total` (integer | null, optional)
- `rating_distribution` (object | null, optional): Ratings per star, keyed "1" to "5".

## FAQ

### What does "Get Boozt product" do?

Read one product of Boozt from its URL or its id (the number at the end of its URL, which Search Boozt products returns), in the store of its URL, else the Swiss one (CHF), or, with country, in the store that delivers to that country: name, brand, price and struck-through price as the page shows them, the place it ships to, the deal line and badges, pictures, the selected colour and the other colours, each size with its stock, the delivery line, the description, the product details, the breadcrumb, and the rating, rating count and written reviews the page shows (null when nobody rated it). Prices shown are those with Boozt's deal switch on, its default; in Switzerland the deal applies from 2 items for CHF 69 in total. A product that no longer exists fails with cause "not_found", a country Boozt does not deliver to with cause "no_delivery".

### How do I automatically get Boozt product on boozt.com?

Ask an AI agent connected to Reduck to run reduck/boozt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boozt.com/get-product

### Is there a boozt.com API to get Boozt product?

You do not need one. "Get Boozt product" drives the real boozt.com pages in a browser, so it works whether or not boozt.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, sku, url, deal, name, brand, color, price, sizes, badges, colors, images, rating, details, reviews, currency, delivery, in_stock, ships_to, condition, breadcrumb, list_price, price_text, description, availability, review_count, reviews_total, shipping_price, rating_distribution.

### Do I need to be logged in to boozt.com?

No. It only uses pages of boozt.com that are reachable without signing in.

### Does it change anything on boozt.com, or only read data?

It only reads. It looks things up on boozt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boozt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boozt.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boozt.com/get-product
