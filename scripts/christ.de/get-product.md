# Get CHRIST product

Automatically get CHRIST product on christ.de. Read one product of the German jeweller CHRIST (christ.de) by its id or its URL: name, brand, price in euros, price before the discount, badges, pictures, stock line, delivery line with its cost in Germany, condition, voucher code shown on the page, sizes and colours with their stock, attributes, description, breadcrumb, rating and reviews (the newest 80). A ring opened without a size gives the stock of the product as a whole: pass the id of a size, from options, for the stock of that size. Fails when the shop no longer has the product.

- Site: christ.de
- Address: `reduck/christ.de/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/christ.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/christ.de/get-product
```

## Input

- `product` (string, required): The product's id (89147212), from Search CHRIST products, or the URL of its page on christ.de.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay without the coupon.
- `badges` (array, required)
- `coupon` (string | null, required): The voucher code to type to pay less than price, what it saves and its condition, in the shop's words, for example "Erhalte mit dem Code HEY2027 einen Rabatt von 27 € ab einem Einkaufswert von 129 €. Nur bis 03.01.27." Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `options` (array, required): The colours and the sizes of the product. Empty when it has none.
- `reviews` (array | null, required): The newest reviews, 80 at most. Empty when there is none, null when they could not be read.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line with its cost, for example "Lieferzeit 1-3 Werktage (innerhalb Deutschland) zzgl. 3,99 €".
- `ships_to` (string | null, required): The place the delivery line names, for example "innerhalb Deutschland".
- `condition` (string | null, required): "2. CHANCE" for a second-chance item. Null for a new one.
- `promotion` (object | null, required): The first voucher of coupon in parts: its label, its text and its code. price does not include it.
- `attributes` (object, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price. Null when the page shows none.
- `price_text` (string | null, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line, for example "sofort lieferbar" or "Bald wieder lieferbar. Leider ist dieser Artikel momentan nicht verfügbar".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The standard delivery cost in Germany. Null when the page shows none, as for an item out of stock.
- `list_price_label` (string | null, required): "UVP**" when the struck-through price is the maker's recommended price.

## FAQ

### What does "Get CHRIST product" do?

Read one product of the German jeweller CHRIST (christ.de) by its id or its URL: name, brand, price in euros, price before the discount, badges, pictures, stock line, delivery line with its cost in Germany, condition, voucher code shown on the page, sizes and colours with their stock, attributes, description, breadcrumb, rating and reviews (the newest 80). A ring opened without a size gives the stock of the product as a whole: pass the id of a size, from options, for the stock of that size. Fails when the shop no longer has the product.

### How do I automatically get CHRIST product on christ.de?

Ask an AI agent connected to Reduck to run reduck/christ.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/christ.de/get-product

### Is there a christ.de API to get CHRIST product?

You do not need one. "Get CHRIST product" drives the real christ.de pages in a browser, so it works whether or not christ.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, options, reviews, currency, delivery, ships_to, condition, promotion, attributes, breadcrumb, list_price, price_text, description, availability, review_count, shipping_price, list_price_label.

### Do I need to be logged in to christ.de?

No. It only uses pages of christ.de that are reachable without signing in.

### Does it change anything on christ.de, or only read data?

It only reads. It looks things up on christ.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/christ.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/christ.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/christ.de/get-product
