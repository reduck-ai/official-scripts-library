# Get cyfrowe.pl product

Automatically get cyfrowe.pl product on cyfrowe.pl. Read one product of cyfrowe.pl, the Polish camera and video shop, from the link of its page, as Search cyfrowe.pl products returns it. Returns name, brand, product code, EAN, price in złoty without a promo code, the promo codes with the price each gives (coupon), the price before the discount, the lowest price of the last 30 days, installments, pictures, stock line, delivery line with its lowest cost (0 when free) and every delivery option, the stock of each store, condition (new or second-hand, as the page writes it), rating, review count and all the reviews, the promotions of the product with their terms and end date (cashback, trade-in), the products sold cheaper with it, the variants with their links, the new, second-hand or rental offers of the same model, breadcrumb, key attributes, specification and description. A model that is no longer sold has no price. The site names no delivery place, so the product takes none. A link to a product that does not exist fails with an error that says so. Texts are in Polish.

- Site: cyfrowe.pl
- Address: `reduck/cyfrowe.pl/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cyfrowe.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/get-product
```

## Input

- `url` (string, required): The link of the product's page on cyfrowe.pl, e.g. https://www.cyfrowe.pl/aparat-cyfrowy-canon-eos-r6-body-mark-ii-p.html.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay without a promo code. Null when the page shows none.
- `coupon` (string | null, required): The promo code to type to pay less than price, with the price it gives, in the page's words, e.g. "5 788,00 zł z kodem LC85". With several, all of them.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (null, required): Null: the site names no delivery place.
- `condition` (string | null, required)
- `list_price` (number | null, required): The price struck through beside price.
- `product_id` (string | null, required)
- `availability` (string | null, required): The stock line, e.g. "Wysyłamy w 24h", "Wyprzedany" or "Koniec modelu".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The lowest delivery cost the page gives, 0 when delivery is free.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `stores` (array, optional)
- `coupons` (array, optional)
- `options` (array, optional)
- `reviews` (array, optional)
- `breadcrumb` (array, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `stock_level` (string | null, optional)
- `installments` (string | null, optional)
- `other_offers` (array, optional)
- `bundle_offers` (array, optional)
- `specification` (array, optional)
- `discount_label` (string | null, optional)
- `key_attributes` (array, optional)
- `delivery_options` (array, optional)
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get cyfrowe.pl product" do?

Read one product of cyfrowe.pl, the Polish camera and video shop, from the link of its page, as Search cyfrowe.pl products returns it. Returns name, brand, product code, EAN, price in złoty without a promo code, the promo codes with the price each gives (coupon), the price before the discount, the lowest price of the last 30 days, installments, pictures, stock line, delivery line with its lowest cost (0 when free) and every delivery option, the stock of each store, condition (new or second-hand, as the page writes it), rating, review count and all the reviews, the promotions of the product with their terms and end date (cashback, trade-in), the products sold cheaper with it, the variants with their links, the new, second-hand or rental offers of the same model, breadcrumb, key attributes, specification and description. A model that is no longer sold has no price. The site names no delivery place, so the product takes none. A link to a product that does not exist fails with an error that says so. Texts are in Polish.

### How do I automatically get cyfrowe.pl product on cyfrowe.pl?

Ask an AI agent connected to Reduck to run reduck/cyfrowe.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/get-product

### Is there a cyfrowe.pl API to get cyfrowe.pl product?

You do not need one. "Get cyfrowe.pl product" drives the real cyfrowe.pl pages in a browser, so it works whether or not cyfrowe.pl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ean, url, name, brand, price, coupon, images, rating, stores, coupons, options, reviews, currency, delivery, ships_to, condition, breadcrumb, list_price, product_id, promotions, description, stock_level, availability, installments, other_offers, review_count, bundle_offers, specification, discount_label, key_attributes, shipping_price, delivery_options, lowest_price_30_days.

### Do I need to be logged in to cyfrowe.pl?

No. It only uses pages of cyfrowe.pl that are reachable without signing in.

### Does it change anything on cyfrowe.pl, or only read data?

It only reads. It looks things up on cyfrowe.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cyfrowe.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cyfrowe.pl/get-product
