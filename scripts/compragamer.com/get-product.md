# Get CompraGamer product

Automatically get CompraGamer product on compragamer.com. Read one CompraGamer (Argentina) product from its URL or its id: name, brand, category path, SKU, its best price in Argentine pesos (paid by bank deposit or transfer) with the struck-through price when the page shows a discount, the price with other payment methods, the price without national taxes, the stock line, the warranty, all its pictures and its specifications by section. CompraGamer shows no ratings or reviews, and gives a delivery date only once a postal code is entered, so delivery is null. A product that CompraGamer no longer sells fails with an error.

- Site: compragamer.com
- Address: `reduck/compragamer.com/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/compragamer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/compragamer.com/get-product
```

## Input

- `id` (integer, optional): CompraGamer's product id (the id of search-products), e.g. 7738. Give url or id.
- `url` (string, optional): The product page, e.g. https://compragamer.com/producto/Mouse_Logitech_G305_Wireless_2_4Ghz_Lightspeed_Hero_Black_99g_250Hs_7738 (the url of search-products).

## Output

- `id` (integer, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Mejor precio: the price paid by bank deposit or transfer.
- `images` (array, required)
- `rating` (number | null, required): Null: CompraGamer shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows delivery only for a postal code.
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line of the page, e.g. "Stock disponible".
- `review_count` (integer | null, required): Null: CompraGamer shows no reviews.
- `shipping_price` (number | null, required): Null: the page shows delivery only for a postal code.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `warranty` (string | null, optional): The warranty line, e.g. "Garantía - 12 meses".
- `categories` (array, optional): The category path of the page, e.g. ["Periféricos", "Mouses"].
- `list_price` (number | null, optional): The struck-through price above the best price, when the page shows one.
- `specifications` (array, optional)
- `other_payment_price` (number | null, optional): Otros medios de pago: the price paid by card or in instalments.
- `price_without_taxes` (number | null, optional): Precio s/imp. nac.: the best price without national taxes.

## FAQ

### What does "Get CompraGamer product" do?

Read one CompraGamer (Argentina) product from its URL or its id: name, brand, category path, SKU, its best price in Argentine pesos (paid by bank deposit or transfer) with the struck-through price when the page shows a discount, the price with other payment methods, the price without national taxes, the stock line, the warranty, all its pictures and its specifications by section. CompraGamer shows no ratings or reviews, and gives a delivery date only once a postal code is entered, so delivery is null. A product that CompraGamer no longer sells fails with an error.

### How do I automatically get CompraGamer product on compragamer.com?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/get-product

### Is there a compragamer.com API to get CompraGamer product?

You do not need one. "Get CompraGamer product" drives the real compragamer.com pages in a browser, so it works whether or not compragamer.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, brand, price, images, rating, currency, delivery, warranty, condition, categories, list_price, availability, review_count, shipping_price, specifications, other_payment_price, price_without_taxes.

### Do I need to be logged in to compragamer.com?

No. It only uses pages of compragamer.com that are reachable without signing in.

### Does it change anything on compragamer.com, or only read data?

It only reads. It looks things up on compragamer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/compragamer.com/get-product
