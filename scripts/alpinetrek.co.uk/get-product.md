# Get Alpinetrek.co.uk product

Automatically get Alpinetrek.co.uk product on alpinetrek.co.uk. Read one product of alpinetrek.co.uk (the Bergfreunde outdoor shop for the United Kingdom) from its URL: id (article number), url, name, brand, price and its label, coupon, list_price (the struck-through price), the 30-day best price line, notice ("Model to be discontinued"), currency (GBP), the gallery images, the selected colour, every colour and size with its discount badge or whether it is in stock, availability (the stock line, else the delivery time), delivery (the delivery-time line), shipping_price (0 when the page says delivery is free, else the shop's delivery cost) with its label, ships_to, rating, review_count, the reviews the page shows (author, date, stars, title, text, advantages, disadvantages, recommended use), attributes, description and GTIN. coupon is what the shopper must do to pay less than price: the shop's voucher for opening a customer account, with its minimum order and terms; it is null when the page shows none. Price, sizes and stock are those of the variant the page opens on. The shop delivers to the United Kingdom only. A link that is not a product page fails with an error that names the page it opened.

- Site: alpinetrek.co.uk
- Address: `reduck/alpinetrek.co.uk/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpinetrek.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpinetrek.co.uk/get-product
```

## Input

- `url` (string, required): The product's URL on www.alpinetrek.co.uk, as search-products gives it.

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
- `list_price` (number | null, required)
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
- `notice` (string | null, optional): The line under the price about the model, such as "Model to be discontinued".
- `reviews` (array, optional)
- `attributes` (array, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `shipping_label` (string | null, optional)
- `list_price_label` (string | null, optional)
- `lowest_30_days_label` (string | null, optional)

## FAQ

### What does "Get Alpinetrek.co.uk product" do?

Read one product of alpinetrek.co.uk (the Bergfreunde outdoor shop for the United Kingdom) from its URL: id (article number), url, name, brand, price and its label, coupon, list_price (the struck-through price), the 30-day best price line, notice ("Model to be discontinued"), currency (GBP), the gallery images, the selected colour, every colour and size with its discount badge or whether it is in stock, availability (the stock line, else the delivery time), delivery (the delivery-time line), shipping_price (0 when the page says delivery is free, else the shop's delivery cost) with its label, ships_to, rating, review_count, the reviews the page shows (author, date, stars, title, text, advantages, disadvantages, recommended use), attributes, description and GTIN. coupon is what the shopper must do to pay less than price: the shop's voucher for opening a customer account, with its minimum order and terms; it is null when the page shows none. Price, sizes and stock are those of the variant the page opens on. The shop delivers to the United Kingdom only. A link that is not a product page fails with an error that names the page it opened.

### How do I automatically get Alpinetrek.co.uk product on alpinetrek.co.uk?

Ask an AI agent connected to Reduck to run reduck/alpinetrek.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinetrek.co.uk/get-product

### Is there a alpinetrek.co.uk API to get Alpinetrek.co.uk product?

You do not need one. "Get Alpinetrek.co.uk product" drives the real alpinetrek.co.uk pages in a browser, so it works whether or not alpinetrek.co.uk offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, gtin, name, brand, color, price, sizes, stock, colors, coupon, images, notice, rating, reviews, currency, delivery, ships_to, condition, attributes, list_price, description, price_label, availability, review_count, shipping_label, shipping_price, list_price_label, lowest_30_days_label.

### Do I need to be logged in to alpinetrek.co.uk?

No. It only uses pages of alpinetrek.co.uk that are reachable without signing in.

### Does it change anything on alpinetrek.co.uk, or only read data?

It only reads. It looks things up on alpinetrek.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpinetrek.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinetrek.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpinetrek.co.uk/get-product
