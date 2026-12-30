# Get Bergfreunde.eu product

Automatically get Bergfreunde.eu product on bergfreunde.eu. Read one product of bergfreunde.eu (the English shop for Europe) from its URL: id (article number), url, name, brand, price and its label, coupon, list_price (the struck-through price), the 30-day best price line, currency (EUR), the gallery images, the selected colour, every colour and size with its discount badge or whether it is in stock, availability (the stock line, else the delivery time), delivery (the delivery-time line), shipping_price (0 when the page says delivery is free, else the shop's delivery cost to the country) with its label, ships_to, rating, review_count, the first reviews the page shows (author, date, stars, title, text, advantages, disadvantages, recommended use), attributes, description and GTIN. coupon is what the shopper must do to pay less than price: the shop's voucher for opening a customer account, with its minimum order and terms; it is null on a product its terms exclude and when the page shows none. Price, sizes and stock are those of the variant the page opens on. country sets the delivery country, one of the 27 the shop delivers to; without it the shop shows Germany. A link that is not a product page fails with an error that names the page it opened.

- Site: bergfreunde.eu
- Address: `reduck/bergfreunde.eu/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.eu/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/get-product
```

## Input

- `url` (string, required): The product's URL on www.bergfreunde.eu, as search-products gives it.
- `country` (string, optional): Delivery country, as a code. The shop delivers to these countries only. Default: the one the shop shows, Germany.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, with its condition: the shop's voucher for opening a customer account, which the page shows for all its products. Null for products its terms exclude (food, gift vouchers), and when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `id` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `stock` (string | null, optional)
- `colors` (array, optional)
- `reviews` (array, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `shipping_label` (string | null, optional)
- `list_price_label` (string | null, optional)
- `lowest_30_days_label` (string | null, optional)

## FAQ

### What does "Get Bergfreunde.eu product" do?

Read one product of bergfreunde.eu (the English shop for Europe) from its URL: id (article number), url, name, brand, price and its label, coupon, list_price (the struck-through price), the 30-day best price line, currency (EUR), the gallery images, the selected colour, every colour and size with its discount badge or whether it is in stock, availability (the stock line, else the delivery time), delivery (the delivery-time line), shipping_price (0 when the page says delivery is free, else the shop's delivery cost to the country) with its label, ships_to, rating, review_count, the first reviews the page shows (author, date, stars, title, text, advantages, disadvantages, recommended use), attributes, description and GTIN. coupon is what the shopper must do to pay less than price: the shop's voucher for opening a customer account, with its minimum order and terms; it is null on a product its terms exclude and when the page shows none. Price, sizes and stock are those of the variant the page opens on. country sets the delivery country, one of the 27 the shop delivers to; without it the shop shows Germany. A link that is not a product page fails with an error that names the page it opened.

### How do I automatically get Bergfreunde.eu product on bergfreunde.eu?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.eu/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/get-product

### Is there a bergfreunde.eu API to get Bergfreunde.eu product?

You do not need one. "Get Bergfreunde.eu product" drives the real bergfreunde.eu pages in a browser, so it works whether or not bergfreunde.eu offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, url, gtin, name, brand, color, price, sizes, stock, colors, coupon, images, rating, reviews, currency, delivery, ships_to, condition, attributes, list_price, description, price_label, availability, review_count, shipping_label, shipping_price, list_price_label, lowest_30_days_label.

### Do I need to be logged in to bergfreunde.eu?

No. It only uses pages of bergfreunde.eu that are reachable without signing in.

### Does it change anything on bergfreunde.eu, or only read data?

It only reads. It looks things up on bergfreunde.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.eu/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.eu/get-product
