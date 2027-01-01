# Get Cobasi product

Automatically get Cobasi product on cobasi.com.br. Get one product of Cobasi (cobasi.com.br, the Brazilian pet, home and garden shop) from its URL or its id, as Search Cobasi products returns them: name, brand, price in Brazilian reais, struck-through price and discount when reduced, installments, price for Compra Programada subscribers, price per kilo or unit, badges, pictures, stock, sizes with their own prices, description and specifications. Pass zipCode (a Brazilian CEP) to get the delivery options with their cost and time, and the stores where it can be picked up; without it the page names no place and these fields are null. When the site does not answer for that CEP, ships_to is null and the rest of the product is still returned. A size out of stock has a null price and the site's line as availability, and the site quotes no delivery for it. The site shows no ratings or reviews. A product that Cobasi no longer has is refused.

- Site: cobasi.com.br
- Address: `reduck/cobasi.com.br/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cobasi.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/get-product
```

## Input

- `id` (string, optional): The product's id, the number at the end of its address, for example 3310549. The page then chooses the size.
- `url` (string, optional): The product's page on cobasi.com.br, for example https://www.cobasi.com.br/racao-golden-special-para-caes-adultos-frango-e-carne-3310549/p?idsku=310549. idsku chooses the size. Give url or id.
- `zipCode` (string, optional): A Brazilian CEP to deliver to, for example 01310-100.

## Output

- `id` (string, required)
- `sku` (string, required): The selected size.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without a subscription. Null when the size is out of stock.
- `coupon` (string | null, required): What the shopper does to pay less than price, in the page's words: the price with Compra Programada, Cobasi's repeat orders, and its discount, for example "Programe e economize - Facilite sua rotina com a Compra Programada: R$ 143,99 -10%". Null when the page offers none.
- `images` (array, required)
- `rating` (number | null, required): Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery line the page lists for the CEP.
- `ships_to` (string | null, required): The CEP the delivery is for.
- `condition` (string | null, required): Null: the site states none.
- `availability` (string | null, required): The out of stock line, else with zipCode the first pickup or delivery line. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of that delivery, 0 when free.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `barcode` (string | null, optional)
- `in_stock` (boolean, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when there is no discount.
- `variations` (array, optional)
- `description` (string | null, optional)
- `installments` (string | null, optional): The line under the price, for example "ou 3x de R$ 183,30 sem juros".
- `pickup_stores` (array, optional)
- `discount_label` (string | null, optional)
- `price_per_unit` (array, optional): As the page writes it, for example "Preço por Kg R$ 10,67".
- `specifications` (object, optional)
- `delivery_options` (array, optional)
- `subscriber_price` (number | null, optional): The price with Compra Programada, Cobasi's repeat orders.

## FAQ

### What does "Get Cobasi product" do?

Get one product of Cobasi (cobasi.com.br, the Brazilian pet, home and garden shop) from its URL or its id, as Search Cobasi products returns them: name, brand, price in Brazilian reais, struck-through price and discount when reduced, installments, price for Compra Programada subscribers, price per kilo or unit, badges, pictures, stock, sizes with their own prices, description and specifications. Pass zipCode (a Brazilian CEP) to get the delivery options with their cost and time, and the stores where it can be picked up; without it the page names no place and these fields are null. When the site does not answer for that CEP, ships_to is null and the rest of the product is still returned. A size out of stock has a null price and the site's line as availability, and the site quotes no delivery for it. The site shows no ratings or reviews. A product that Cobasi no longer has is refused.

### How do I automatically get Cobasi product on cobasi.com.br?

Ask an AI agent connected to Reduck to run reduck/cobasi.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/get-product

### Is there a cobasi.com.br API to get Cobasi product?

You do not need one. "Get Cobasi product" drives the real cobasi.com.br pages in a browser, so it works whether or not cobasi.com.br offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, name, brand, price, badges, coupon, images, rating, seller, barcode, currency, delivery, in_stock, ships_to, condition, breadcrumb, highlights, list_price, variations, description, availability, installments, review_count, pickup_stores, discount_label, price_per_unit, shipping_price, specifications, delivery_options, subscriber_price.

### Do I need to be logged in to cobasi.com.br?

No. It only uses pages of cobasi.com.br that are reachable without signing in.

### Does it change anything on cobasi.com.br, or only read data?

It only reads. It looks things up on cobasi.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cobasi.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cobasi.com.br/get-product
