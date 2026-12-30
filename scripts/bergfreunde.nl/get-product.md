# Get Bergfreunde.nl product

Automatically get Bergfreunde.nl product on bergfreunde.nl. Read one product of bergfreunde.nl (the Dutch shop) from its URL: id (article number), url, name, brand, price and its label, coupon, list_price (the struck-through price), the 30-day best price line, currency (EUR), the gallery images, the selected colour, every colour and size with its discount badge or whether it is in stock, availability (the stock line, else the delivery time), delivery (the delivery-time line, "Levertijd: 2-4 werkdagen"), shipping_price (0 when the page says delivery is free, else the shop's delivery cost to the country) with its label, ships_to, rating, review_count, the reviews the page shows (author, date, stars, title, text, advantages, disadvantages, recommended use), attributes, description and GTIN. coupon is what the shopper must do to pay less than price: the shop's welcome discount for opening a customer account, with its minimum order and terms; it is null for the gift voucher, which its terms exclude. Price, sizes and stock are those of the variant the page opens on. country sets the delivery country, the Netherlands (the default) or Belgium, the only two the shop delivers to. A link that is not a product page fails with an error that names the page it opened.

- Site: bergfreunde.nl
- Address: `reduck/bergfreunde.nl/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.nl/get-product
```

## Input

- `url` (string, required): The product's URL on www.bergfreunde.nl, as search-products gives it.
- `country` (string, optional): Delivery country, as a code: NL (the Netherlands) or BE (Belgium), the only two the shop delivers to. Default: the one the shop shows, the Netherlands.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, with its condition: the shop's welcome discount for opening a customer account. Null for the gift voucher, which its terms exclude, and when the page shows none.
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

### What does "Get Bergfreunde.nl product" do?

Read one product of bergfreunde.nl (the Dutch shop) from its URL: id (article number), url, name, brand, price and its label, coupon, list_price (the struck-through price), the 30-day best price line, currency (EUR), the gallery images, the selected colour, every colour and size with its discount badge or whether it is in stock, availability (the stock line, else the delivery time), delivery (the delivery-time line, "Levertijd: 2-4 werkdagen"), shipping_price (0 when the page says delivery is free, else the shop's delivery cost to the country) with its label, ships_to, rating, review_count, the reviews the page shows (author, date, stars, title, text, advantages, disadvantages, recommended use), attributes, description and GTIN. coupon is what the shopper must do to pay less than price: the shop's welcome discount for opening a customer account, with its minimum order and terms; it is null for the gift voucher, which its terms exclude. Price, sizes and stock are those of the variant the page opens on. country sets the delivery country, the Netherlands (the default) or Belgium, the only two the shop delivers to. A link that is not a product page fails with an error that names the page it opened.

### How do I automatically get Bergfreunde.nl product on bergfreunde.nl?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.nl/get-product

### Is there a bergfreunde.nl API to get Bergfreunde.nl product?

You do not need one. "Get Bergfreunde.nl product" drives the real bergfreunde.nl pages in a browser, so it works whether or not bergfreunde.nl offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, url, gtin, name, brand, color, price, sizes, stock, colors, coupon, images, rating, reviews, currency, delivery, ships_to, condition, attributes, list_price, description, price_label, availability, review_count, shipping_label, shipping_price, list_price_label, lowest_30_days_label.

### Do I need to be logged in to bergfreunde.nl?

No. It only uses pages of bergfreunde.nl that are reachable without signing in.

### Does it change anything on bergfreunde.nl, or only read data?

It only reads. It looks things up on bergfreunde.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.nl/get-product
