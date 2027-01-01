# Get Amevista product

Automatically get Amevista product on amevista.com. Read one product of Amevista (sunglasses, eyeglasses, ski masks) from its link or its product id: name, brand, price and currency, the price before a discount and the lowest price of the last 30 days when the page shows them, the promotion on prescription lenses with its code, pictures, delivery line, sizes with their stock, lens types, the other colours with their prices, description, attributes, rating and reviews. country opens the same product in the store of another country, with its price, currency and delivery date; without it, the store of the link is read, or Italy's. A product that the store does not sell fails with a not_found error. The shop shows no delivery price before the cart, so shipping_price is null; declared_shipping_rate is the rate the page declares to search engines.

- Site: amevista.com
- Address: `reduck/amevista.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amevista.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amevista.com/get-product
```

## Input

- `id` (string, optional): Product id, as Search Amevista products returns it. Used when url is not given.
- `url` (string, optional): Link of the product page, as Search Amevista products returns it.
- `country` (string, optional): Country code of the store to read and to deliver to (IT, FR, DE, GB, US), from the countries of Amevista's own picker. Default: the store of the link, else IT.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The promotion beside the price, then the page's banner with its code.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the size that the page selects.
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `list_price` (number | null, required): The struck-through price. Null when the page shows none.
- `availability` (string | null, required): The stock line, else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `colors` (array | null, optional): Null when the shop did not answer this part.
- `options` (array, optional)
- `reviews` (array | null, optional): Null when the shop did not answer this part.
- `discount` (string | null, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `lens_types` (array, optional): The lenses the page offers to customise the frame with. Empty when it offers none.
- `price_note` (string | null, optional): The words under the price, for example "IVA inclusa".
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `installments` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)
- `declared_shipping_rate` (object | null, optional): The delivery rate that the page declares to search engines and does not draw. Null when it declares none.

## FAQ

### What does "Get Amevista product" do?

Read one product of Amevista (sunglasses, eyeglasses, ski masks) from its link or its product id: name, brand, price and currency, the price before a discount and the lowest price of the last 30 days when the page shows them, the promotion on prescription lenses with its code, pictures, delivery line, sizes with their stock, lens types, the other colours with their prices, description, attributes, rating and reviews. country opens the same product in the store of another country, with its price, currency and delivery date; without it, the store of the link is read, or Italy's. A product that the store does not sell fails with a not_found error. The shop shows no delivery price before the cart, so shipping_price is null; declared_shipping_rate is the rate the page declares to search engines.

### How do I automatically get Amevista product on amevista.com?

Ask an AI agent connected to Reduck to run reduck/amevista.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amevista.com/get-product

### Is there a amevista.com API to get Amevista product?

You do not need one. "Get Amevista product" drives the real amevista.com pages in a browser, so it works whether or not amevista.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, brand, price, colors, coupon, images, rating, options, reviews, currency, delivery, discount, ships_to, condition, attributes, breadcrumb, lens_types, list_price, price_note, price_text, description, availability, installments, review_count, shipping_price, lowest_price_30_days, declared_shipping_rate.

### Do I need to be logged in to amevista.com?

No. It only uses pages of amevista.com that are reachable without signing in.

### Does it change anything on amevista.com, or only read data?

It only reads. It looks things up on amevista.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amevista.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amevista.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amevista.com/get-product
