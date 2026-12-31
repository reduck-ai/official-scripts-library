# Get Anker product

Automatically get Anker product on anker.com. Read one product of the Anker store (anker.com: Anker, soundcore, eufy) from its URL or its handle, the last part of the URL, optionally for one variant. Returns its name, price, the price before a discount when the page strikes one, the coupons of the page with their code and condition (price never includes them: the shopper ticks the box or types the code), the savings label and the bulk discount, stock, standard delivery and the faster paid options, rating, review count and the first reviews, pictures, options, every variant with its regular price and stock, features and description. When the product is sold out, price is null and availability has the words of the page. country picks the store of a country (DE, US, GB, NL, ES, MX, CA, AU, SE, IE, CZ; AT and BE use the German and the Dutch store, as the site does); without it, the store of the URL, else the German one. ships_to names the store that was read, when the page names it. A product that the store does not have is refused.

- Site: anker.com
- Address: `reduck/anker.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anker.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anker.com/get-product
```

## Input

- `product` (string, required): The product's URL (https://www.anker.com/de/products/<handle>, a ?variant= in it selects that variant), as search-products and list_deals return it, or its handle.
- `country` (string, optional): Country code of the store to read, for example DE or US. Omit for the store of the URL, else Germany. A product can have another handle in another store.
- `variant_id` (string, optional): A variant of the product, by its id from variants. Omit for the variant of the URL, else the one the page selects.

## Output

- `url` (string, required): The page of the variant read.
- `name` (string, required)
- `price` (number | null, required): The price the page shows, without the coupon. Null when it shows none (sold out).
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, for example "40,00€ Rabattcoupon mit Code WS24A110AM1MC". Several are separated by a semicolon. Null when the page shows none.
- `handle` (string, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `options` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The standard delivery line, in the page's words.
- `ships_to` (string | null, required): The country and the language of the store, as the page names them, for example "Deutschland / Deutsch".
- `variants` (array, required)
- `condition` (string | null, required): The words at the end of the name of a refurbished product, for example "Generalüberholt". Null for a new one.
- `list_price` (number | null, required): The price that the page strikes through beside price. Null when it strikes none.
- `availability` (string | null, required): The line in the place of the price when the product is sold out ("Ausverkauft"), else the standard delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What standard delivery adds to price. 0 when the page says it is free with no condition. Null when the page gives no price, or one with a condition.
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The badges on the picture, for example "40,00€ Rabatt".
- `reviews` (array | null, optional): The first reviews, as the page shows them. Empty when nobody reviewed the product, null when they did not load in time.
- `category` (string | null, optional)
- `features` (array, optional)
- `in_stock` (boolean | null, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `variant_id` (string | null, optional)
- `description` (string | null, optional)
- `bulk_discount` (string | null, optional): The price for many pieces, in the page's words. Null when the page shows none.
- `savings_label` (string | null, optional): The words beside the price about what the coupon saves, for example "Save $17.00". The saving is not in price.
- `shipping_options` (array, optional)

## FAQ

### What does "Get Anker product" do?

Read one product of the Anker store (anker.com: Anker, soundcore, eufy) from its URL or its handle, the last part of the URL, optionally for one variant. Returns its name, price, the price before a discount when the page strikes one, the coupons of the page with their code and condition (price never includes them: the shopper ticks the box or types the code), the savings label and the bulk discount, stock, standard delivery and the faster paid options, rating, review count and the first reviews, pictures, options, every variant with its regular price and stock, features and description. When the product is sold out, price is null and availability has the words of the page. country picks the store of a country (DE, US, GB, NL, ES, MX, CA, AU, SE, IE, CZ; AT and BE use the German and the Dutch store, as the site does); without it, the store of the URL, else the German one. ships_to names the store that was read, when the page names it. A product that the store does not have is refused.

### How do I automatically get Anker product on anker.com?

Ask an AI agent connected to Reduck to run reduck/anker.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anker.com/get-product

### Is there a anker.com API to get Anker product?

You do not need one. "Get Anker product" drives the real anker.com pages in a browser, so it works whether or not anker.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, variant_id.

### What does it return?

It returns sku, url, gtin, name, brand, price, badges, coupon, handle, images, rating, options, reviews, category, currency, delivery, features, in_stock, ships_to, variants, condition, breadcrumb, list_price, price_text, variant_id, description, availability, review_count, bulk_discount, savings_label, shipping_price, shipping_options.

### Do I need to be logged in to anker.com?

No. It only uses pages of anker.com that are reachable without signing in.

### Does it change anything on anker.com, or only read data?

It only reads. It looks things up on anker.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anker.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anker.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anker.com/get-product
