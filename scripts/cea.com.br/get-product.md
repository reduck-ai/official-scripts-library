# Get C&A Brazil product

Automatically get C&A Brazil product on cea.com.br. Read one product of cea.com.br (C&A Brazil) from its link or its product id, as Search C&A Brazil products returns them. Returns its name, reference, brand, seller, price in reais and the struck-through price when reduced, the coupon or multi-buy offers that lower its price (for example "2 por R$199; cupom MAISPROMO: 30% off em 3 peças ou mais"), labels, pictures, sizes with their stock, the other colors of the model with their links and prices, average rating, review count, the reviews its page lists (the positive ones, up to 50), category and description. With zipCode, a Brazilian postcode (CEP), it adds the delivery line with its cost, the delivery price, and every delivery and store pickup option for that place; without it the page names no place and these fields are null. A sold-out product has no price and its availability is "Produto Indisponível". A product that does not exist fails with cause "not_found".

- Site: cea.com.br
- Address: `reduck/cea.com.br/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cea.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cea.com.br/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it. Give url or id.
- `url` (string, optional): The link of the product page, for example https://www.cea.com.br/<name>/p. Give url or id.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100, for the delivery and pickup lines.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without the coupon. Null when the product is sold out: the page then shows no price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line for the postcode, with its cost.
- `ships_to` (string | null, required): The postcode the page names, null without zipCode.
- `condition` (string | null, required)
- `availability` (string | null, required): "Produto Indisponível" when sold out, else the first pickup or delivery line for the postcode. Null without zipCode: the page then shows no stock line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional): The products of the same model in each color, this one included.
- `coupon` (string | null, optional): What to do to pay less than price, in the page's words: a code to type, with what it saves and its condition ("cupom MAISPROMO: 30% off em 3 peças ou mais"), or a price for several ("2 por R$199"). Several are separated by "; ". Null when there is none, left out when the site did not give its labels.
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `category` (array, optional)
- `in_stock` (boolean, optional)
- `reference` (string | null, optional): The code the page shows ("Codigo do produto").
- `list_price` (number | null, optional): The struck-through price, null when none.
- `description` (string | null, optional)
- `delivery_options` (array, optional)

## FAQ

### What does "Get C&A Brazil product" do?

Read one product of cea.com.br (C&A Brazil) from its link or its product id, as Search C&A Brazil products returns them. Returns its name, reference, brand, seller, price in reais and the struck-through price when reduced, the coupon or multi-buy offers that lower its price (for example "2 por R$199; cupom MAISPROMO: 30% off em 3 peças ou mais"), labels, pictures, sizes with their stock, the other colors of the model with their links and prices, average rating, review count, the reviews its page lists (the positive ones, up to 50), category and description. With zipCode, a Brazilian postcode (CEP), it adds the delivery line with its cost, the delivery price, and every delivery and store pickup option for that place; without it the page names no place and these fields are null. A sold-out product has no price and its availability is "Produto Indisponível". A product that does not exist fails with cause "not_found".

### How do I automatically get C&A Brazil product on cea.com.br?

Ask an AI agent connected to Reduck to run reduck/cea.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cea.com.br/get-product

### Is there a cea.com.br API to get C&A Brazil product?

You do not need one. "Get C&A Brazil product" drives the real cea.com.br pages in a browser, so it works whether or not cea.com.br offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, images, rating, seller, reviews, category, currency, delivery, in_stock, ships_to, condition, reference, list_price, description, availability, review_count, shipping_price, delivery_options.

### Do I need to be logged in to cea.com.br?

No. It only uses pages of cea.com.br that are reachable without signing in.

### Does it change anything on cea.com.br, or only read data?

It only reads. It looks things up on cea.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cea.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cea.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cea.com.br/get-product
