# Get BAUHAUS Sweden product

Automatically get BAUHAUS Sweden product on bauhaus.se. Fetch one product of bauhaus.se, the Swedish DIY and garden store, from its link (as Search BAUHAUS Sweden products returns it). Returns name, article number, EAN, brand, pictures, price and ordinary price in SEK with the saving and the last day of the campaign, the comparison price per measure, online stock line, delivery line and delivery cost, rating on 5, review count and the reviews the page shows first (up to 10), badges, breadcrumb, description, technical data, documents and the stock of each BAUHAUS store. Goods sold in fixed quantities show the price of that quantity: price_quantity gives it. shipping_price is the lowest delivery price the page gives ("Från 69:-"). zipCode sets the delivery postcode, which ships_to names; without it ships_to is null and the delivery line is the shop's for Sweden. A link with no product fails with an error that says so. Texts are in Swedish.

- Site: bauhaus.se
- Address: `reduck/bauhaus.se/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.se/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/get-product
```

## Input

- `url` (string, required): The product's page on bauhaus.se, or its path (/skruvdragare-bosch-professional-gsr-12v-31-1x2-0ah).
- `zipCode` (string, optional): A Swedish postcode, for example 11432, for the delivery options and the stock.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, with its condition ("Köp 2 st, betala 169 kr. Lägg till önskat antal produkter från kampanjen i varukorgen för att få rabatten. ...", "Få produkt på köpet"). Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array | null, optional): Null when they could not be read.
- `savings` (string | null, optional)
- `documents` (array, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `store_stock` (array | null, optional): Null when it could not be read.
- `back_in_stock` (string | null, optional)
- `price_quantity` (integer | null, optional)
- `price_valid_to` (string | null, optional)

## FAQ

### What does "Get BAUHAUS Sweden product" do?

Fetch one product of bauhaus.se, the Swedish DIY and garden store, from its link (as Search BAUHAUS Sweden products returns it). Returns name, article number, EAN, brand, pictures, price and ordinary price in SEK with the saving and the last day of the campaign, the comparison price per measure, online stock line, delivery line and delivery cost, rating on 5, review count and the reviews the page shows first (up to 10), badges, breadcrumb, description, technical data, documents and the stock of each BAUHAUS store. Goods sold in fixed quantities show the price of that quantity: price_quantity gives it. shipping_price is the lowest delivery price the page gives ("Från 69:-"). zipCode sets the delivery postcode, which ships_to names; without it ships_to is null and the delivery line is the shop's for Sweden. A link with no product fails with an error that says so. Texts are in Swedish.

### How do I automatically get BAUHAUS Sweden product on bauhaus.se?

Ask an AI agent connected to Reduck to run reduck/bauhaus.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/get-product

### Is there a bauhaus.se API to get BAUHAUS Sweden product?

You do not need one. "Get BAUHAUS Sweden product" drives the real bauhaus.se pages in a browser, so it works whether or not bauhaus.se offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns ean, sku, url, name, brand, price, badges, coupon, images, rating, reviews, savings, currency, delivery, ships_to, condition, documents, attributes, breadcrumb, list_price, price_text, unit_price, description, store_stock, availability, review_count, back_in_stock, price_quantity, price_valid_to, shipping_price.

### Do I need to be logged in to bauhaus.se?

No. It only uses pages of bauhaus.se that are reachable without signing in.

### Does it change anything on bauhaus.se, or only read data?

It only reads. It looks things up on bauhaus.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.se/get-product
