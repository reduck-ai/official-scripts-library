# Get Decathlon Brazil product

Automatically get Decathlon Brazil product on decathlon.com.br. Read one product of Decathlon Brazil (decathlon.com.br, Portuguese site, prices in Brazilian reais; sports retailer and marketplace) from its link or its product id, as Search Decathlon Brazil products returns them. Returns its name, brand, reference, price as the page shows it first (price_note says "no Pix" when it is the price for that payment), the price by card with its installments, the price before the discount, discount, coupon (what to do to pay less than the price: a code to type, several units to buy), the unit price when several units are bought, cashback, badges, seller, every picture of the colour the link opens, stock line, the sizes of that colour with their own price and stock, the other colours with their link, category, description, benefits and technical information, rating, review count, the count for each number of stars and the latest reviews that the page shows. The page selects a size by itself; add ?skuId= with the id of another one to the link to read that one. With zipCode, a Brazilian postcode (CEP), it adds the delivery options there with their time and cost, and the stores where it can be picked up; without it the page names no place and these fields are null. A postcode the store does not deliver to has a null delivery. A product out of stock has a null price and "Produto indisponível" as availability. A product that is gone fails with cause "not_found". An id finds only a product that the site's search still shows: use the link for the others.

- Site: decathlon.com.br
- Address: `reduck/decathlon.com.br/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it. Give url or id.
- `url` (string, optional): The link of the product page, for example https://www.decathlon.com.br/<name>/p, with ?skuId=<id> for one size. Give url or id.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100, for the delivery and pickup lines.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first. Null when out of stock.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: a code to type ("Cupom: CORRE15"), several units to buy ("Leve 2 Ganhe 10%OFF"), or payment by Pix when price does not include it. Several are joined with "; ". price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The postcode the page names, null without zipCode.
- `condition` (string | null, required): Null: the page shows none.
- `availability` (string | null, required): The stock line of the page, else the first delivery or pickup line for the postcode. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `seller` (string | null, optional)
- `sku_id` (string, optional): The size returned.
- `reviews` (array, optional)
- `benefits` (string | null, optional)
- `cashback` (string | null, optional)
- `category` (array, optional)
- `in_stock` (boolean, optional)
- `reference` (string | null, optional): The code the page shows after "REF:".
- `card_price` (number | null, optional)
- `list_price` (number | null, optional): The price before the discount, null when none.
- `price_note` (string | null, optional): "no Pix" when the price is for payment by Pix.
- `description` (string | null, optional)
- `installments` (string | null, optional)
- `pickup_points` (array, optional)
- `delivery_options` (array, optional)
- `discount_percent` (number | null, optional): The number of the "25% OFF" label, null when none.
- `rating_breakdown` (object | null, optional): The number of reviews for each number of stars.
- `quantity_discounts` (array, optional): The "Desconto progressivo" table of the page: the price of each unit when the shopper buys that many. Empty when the page shows none.
- `pix_discount_percent` (number | null, optional)
- `technical_information` (string | null, optional)

## FAQ

### What does "Get Decathlon Brazil product" do?

Read one product of Decathlon Brazil (decathlon.com.br, Portuguese site, prices in Brazilian reais; sports retailer and marketplace) from its link or its product id, as Search Decathlon Brazil products returns them. Returns its name, brand, reference, price as the page shows it first (price_note says "no Pix" when it is the price for that payment), the price by card with its installments, the price before the discount, discount, coupon (what to do to pay less than the price: a code to type, several units to buy), the unit price when several units are bought, cashback, badges, seller, every picture of the colour the link opens, stock line, the sizes of that colour with their own price and stock, the other colours with their link, category, description, benefits and technical information, rating, review count, the count for each number of stars and the latest reviews that the page shows. The page selects a size by itself; add ?skuId= with the id of another one to the link to read that one. With zipCode, a Brazilian postcode (CEP), it adds the delivery options there with their time and cost, and the stores where it can be picked up; without it the page names no place and these fields are null. A postcode the store does not deliver to has a null delivery. A product out of stock has a null price and "Produto indisponível" as availability. A product that is gone fails with cause "not_found". An id finds only a product that the site's search still shows: use the link for the others.

### How do I automatically get Decathlon Brazil product on decathlon.com.br?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/get-product

### Is there a decathlon.com.br API to get Decathlon Brazil product?

You do not need one. "Get Decathlon Brazil product" drives the real decathlon.com.br pages in a browser, so it works whether or not decathlon.com.br offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, url, name, size, brand, color, price, sizes, badges, colors, coupon, images, rating, seller, sku_id, reviews, benefits, cashback, category, currency, delivery, in_stock, ships_to, condition, reference, card_price, list_price, price_note, description, availability, installments, review_count, pickup_points, shipping_price, delivery_options, discount_percent, rating_breakdown, quantity_discounts, pix_discount_percent, technical_information.

### Do I need to be logged in to decathlon.com.br?

No. It only uses pages of decathlon.com.br that are reachable without signing in.

### Does it change anything on decathlon.com.br, or only read data?

It only reads. It looks things up on decathlon.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.br/get-product
