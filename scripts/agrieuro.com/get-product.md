# Get AgriEuro Italy product

Automatically get AgriEuro Italy product on agrieuro.com. Read one product of AgriEuro Italy (agrieuro.com), the garden, farm and workshop machinery shop, from its link or its id, as Search AgriEuro Italy products returns them: name, brand, price in euros, the coupon the page offers (what it saves, the price to pay with it and where to enter it), the crossed-out price with its label (suggested price, or price outside the outlet) and the discount, stock line and number in stock, the delivery line with its estimated dates, shipping price, pictures, rating, review count and the latest reviews the page shows (up to 10), badges, level of use, shop code, EAN, manufacturer code, category path, description and technical data by group. versions lists the versions of the product, for example with another battery, each with its own link, price and stock. For an outlet product, condition is what its name states. A product sold on quote has a null price. price is without the coupon, and coupon is null when the page shows none, as for a sold-out product. When the shop gives the coupon's code only on request, the coupon text says so and does not hold the code. The shop has no choice of delivery place, so ships_to is null. A product that does not exist fails with cause "not_found". Texts are in Italian.

- Site: agrieuro.com
- Address: `reduck/agrieuro.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agrieuro.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/get-product
```

## Input

- `url` (string, required): The product's link (https://www.agrieuro.com/…-p-37542.html) or its id (37542, or 62082_57329 for one version of a product).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): VAT included, without the coupon. Null for a product sold on quote.
- `coupon` (string | null, required): What to do to pay less than price, and what it saves, in the page's words, its lines separated by " | ": the saving, how to get the code, the price to pay with it, and where to enter it. Null when the page shows no coupon, as for a sold-out product.
- `images` (array, required)
- `rating` (number | null, required): Out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the shop names no place.
- `condition` (string | null, required): What the name of an outlet product states, for example "OUTLET - UTILIZZATO PER PROVA". Null for the others.
- `availability` (string | null, required): The stock line, for example Pronta Consegna (in stock) or Esaurito (sold out).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free.
- `ean` (string | null, optional)
- `mpn` (string | null, optional)
- `code` (string | null, optional)
- `brand` (string | null, optional)
- `level` (string | null, optional): For example Hobbistico or Professionale.
- `badges` (array, optional)
- `reviews` (array, optional)
- `versions` (array, optional): The versions of the product (for example with another battery), each with its own link. Empty when there is only one.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The crossed-out price. Null when the page shows none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `stock_detail` (string | null, optional): The line under it, for example "274 prodotti in magazzino".
- `return_policy` (string | null, optional)
- `discount_label` (string | null, optional)
- `technical_data` (array, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get AgriEuro Italy product" do?

Read one product of AgriEuro Italy (agrieuro.com), the garden, farm and workshop machinery shop, from its link or its id, as Search AgriEuro Italy products returns them: name, brand, price in euros, the coupon the page offers (what it saves, the price to pay with it and where to enter it), the crossed-out price with its label (suggested price, or price outside the outlet) and the discount, stock line and number in stock, the delivery line with its estimated dates, shipping price, pictures, rating, review count and the latest reviews the page shows (up to 10), badges, level of use, shop code, EAN, manufacturer code, category path, description and technical data by group. versions lists the versions of the product, for example with another battery, each with its own link, price and stock. For an outlet product, condition is what its name states. A product sold on quote has a null price. price is without the coupon, and coupon is null when the page shows none, as for a sold-out product. When the shop gives the coupon's code only on request, the coupon text says so and does not hold the code. The shop has no choice of delivery place, so ships_to is null. A product that does not exist fails with cause "not_found". Texts are in Italian.

### How do I automatically get AgriEuro Italy product on agrieuro.com?

Ask an AI agent connected to Reduck to run reduck/agrieuro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/get-product

### Is there a agrieuro.com API to get AgriEuro Italy product?

You do not need one. "Get AgriEuro Italy product" drives the real agrieuro.com pages in a browser, so it works whether or not agrieuro.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, mpn, url, code, name, brand, level, price, badges, coupon, images, rating, reviews, currency, delivery, ships_to, versions, condition, breadcrumb, list_price, price_text, description, availability, review_count, stock_detail, return_policy, discount_label, shipping_price, technical_data, list_price_label.

### Do I need to be logged in to agrieuro.com?

No. It only uses pages of agrieuro.com that are reachable without signing in.

### Does it change anything on agrieuro.com, or only read data?

It only reads. It looks things up on agrieuro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agrieuro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agrieuro.com/get-product
