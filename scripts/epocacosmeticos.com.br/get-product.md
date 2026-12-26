# Get Época Cosméticos product

Automatically get Época Cosméticos product on epocacosmeticos.com.br. Read one product of epocacosmeticos.com.br (Época Cosméticos, the Brazilian beauty store) from its link or its product id, as Search Época Cosméticos products returns them. Returns its name, brand, EAN, price in reais (the highlighted one, the Pix price when there is one), card price and installments, price before the discount, seller, labels, pictures, stock line, every size or shade with its price and stock, rating, review count, the latest reviews that the page shows (up to 5), category, description and characteristics, and the offers of the other sellers of the same item with their price and link. The page selects a size or shade by itself; add ?idsku= with the id of another one to the link to read that one. With zipCode, a Brazilian postcode (CEP), it adds the delivery options there with their time and cost; without it the page names no place and these fields are null. A product out of stock has a null price and "Produto Indisponível" as availability. A product that does not exist fails with cause "not_found".

- Site: epocacosmeticos.com.br
- Address: `reduck/epocacosmeticos.com.br/get-product`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epocacosmeticos.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it. Give url or id.
- `url` (string, optional): The link of the product page, for example https://www.epocacosmeticos.com.br/<name>/p, with ?idsku=<id> for one size or shade. Give url or id.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100, for the delivery lines.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The highlighted price. Null when out of stock: the page then shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The postcode the page names, null without zipCode.
- `condition` (string | null, required): Null: the site shows none.
- `availability` (string | null, required): The page's stock line, else the delivery line for the postcode. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional): The code the page shows after "Ref:".
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `sku_id` (string, optional): The size or shade returned.
- `reviews` (array, optional)
- `variant` (string | null, optional)
- `category` (array, optional)
- `in_stock` (boolean, optional)
- `variants` (array, optional)
- `card_price` (number | null, optional)
- `list_price` (number | null, optional): The struck-through price, null when none.
- `price_note` (string | null, optional): "no PIX" when the price is for payment by Pix.
- `description` (string | null, optional)
- `installments` (string | null, optional)
- `other_offers` (array, optional): What "Confira outras ofertas desse produto" lists, without the offer returned.
- `characteristics` (array, optional)
- `delivery_options` (array, optional)
- `discount_percent` (integer | null, optional): The number of the "20% OFF" label, null when the page has none.

## FAQ

### What does "Get Época Cosméticos product" do?

Read one product of epocacosmeticos.com.br (Época Cosméticos, the Brazilian beauty store) from its link or its product id, as Search Época Cosméticos products returns them. Returns its name, brand, EAN, price in reais (the highlighted one, the Pix price when there is one), card price and installments, price before the discount, seller, labels, pictures, stock line, every size or shade with its price and stock, rating, review count, the latest reviews that the page shows (up to 5), category, description and characteristics, and the offers of the other sellers of the same item with their price and link. The page selects a size or shade by itself; add ?idsku= with the id of another one to the link to read that one. With zipCode, a Brazilian postcode (CEP), it adds the delivery options there with their time and cost; without it the page names no place and these fields are null. A product out of stock has a null price and "Produto Indisponível" as availability. A product that does not exist fails with cause "not_found".

### How do I automatically get Época Cosméticos product on epocacosmeticos.com.br?

Ask an AI agent connected to Reduck to run reduck/epocacosmeticos.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/get-product

### Is there a epocacosmeticos.com.br API to get Época Cosméticos product?

You do not need one. "Get Época Cosméticos product" drives the real epocacosmeticos.com.br pages in a browser, so it works whether or not epocacosmeticos.com.br offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, rating, seller, sku_id, reviews, variant, category, currency, delivery, in_stock, ships_to, variants, condition, card_price, list_price, price_note, description, availability, installments, other_offers, review_count, shipping_price, characteristics, delivery_options, discount_percent.

### Do I need to be logged in to epocacosmeticos.com.br?

No. It only uses pages of epocacosmeticos.com.br that are reachable without signing in.

### Does it change anything on epocacosmeticos.com.br, or only read data?

It only reads. It looks things up on epocacosmeticos.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epocacosmeticos.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epocacosmeticos.com.br/get-product
