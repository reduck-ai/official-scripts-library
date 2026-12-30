# Get Bilka product

Automatically get Bilka product on bilka.dk. Read one product page of bilka.dk (Denmark) from its link or its product id, as Search Bilka products returns them: name, brand, price in Danish kroner, the price before a discount (Før), the member price that the page shows for Salling Group Plus members ("Plus pris 49,-", in coupon), badges such as "Spar 50%", offer dates, pictures, online stock line ("På lager online (5+)", "Ikke på lager online", "Sælges ikke online"), Click & Collect line, purchase limit, energy class, EAN, description, specifications, breadcrumb, and every variant with its price and link. With zipCode, a Danish postcode, it asks the page's delivery panel for that postcode and returns the options with their expected date and price: delivery is the first option it lists that is not a pickup in a store, shipping_price its price, ships_to the postcode. Without zipCode the page names no place and no delivery price, so these are null; they are null too for a product not sold online, or when the panel gives no answer (delivery_message then holds what it says). Wine and other goods sold by the case are priced per case, with the unit price in price_notes. Bilka shows no ratings or reviews. An unknown product fails with a not found error.

- Site: bilka.dk
- Address: `reduck/bilka.dk/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bilka.dk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bilka.dk/get-product
```

## Input

- `url` (string, required): The product's page on bilka.dk (https://www.bilka.dk/produkter/lg-55-oled-evo-c65-4k-ai-tv-oled55c65la-2026/200378269/), or its product id (200378269).
- `zipCode` (string, optional): A Danish postcode, for the delivery options and their prices, for example 8000.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional): The lower price the page shows for members of Salling Group Plus, in its words ("Plus pris 49,-"). Null when it shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `summary` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `price_notes` (array, optional): Pack size and unit prices, as the page shows them.
- `availability` (string | null, optional)
- `energy_class` (string | null, optional)
- `max_quantity` (string | null, optional)
- `online_stock` (string | null, optional)
- `review_count` (integer | null, optional)
- `store_pickup` (string | null, optional)
- `offer_validity` (string | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `delivery_message` (string | null, optional)
- `delivery_options` (array, optional)

## FAQ

### What does "Get Bilka product" do?

Read one product page of bilka.dk (Denmark) from its link or its product id, as Search Bilka products returns them: name, brand, price in Danish kroner, the price before a discount (Før), the member price that the page shows for Salling Group Plus members ("Plus pris 49,-", in coupon), badges such as "Spar 50%", offer dates, pictures, online stock line ("På lager online (5+)", "Ikke på lager online", "Sælges ikke online"), Click & Collect line, purchase limit, energy class, EAN, description, specifications, breadcrumb, and every variant with its price and link. With zipCode, a Danish postcode, it asks the page's delivery panel for that postcode and returns the options with their expected date and price: delivery is the first option it lists that is not a pickup in a store, shipping_price its price, ships_to the postcode. Without zipCode the page names no place and no delivery price, so these are null; they are null too for a product not sold online, or when the panel gives no answer (delivery_message then holds what it says). Wine and other goods sold by the case are priced per case, with the unit price in price_notes. Bilka shows no ratings or reviews. An unknown product fails with a not found error.

### How do I automatically get Bilka product on bilka.dk?

Ask an AI agent connected to Reduck to run reduck/bilka.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bilka.dk/get-product

### Is there a bilka.dk API to get Bilka product?

You do not need one. "Get Bilka product" drives the real bilka.dk pages in a browser, so it works whether or not bilka.dk offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, badges, coupon, images, rating, summary, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, price_text, description, price_notes, availability, energy_class, max_quantity, online_stock, review_count, store_pickup, offer_validity, shipping_price, specifications, list_price_text, delivery_message, delivery_options.

### Do I need to be logged in to bilka.dk?

No. It only uses pages of bilka.dk that are reachable without signing in.

### Does it change anything on bilka.dk, or only read data?

It only reads. It looks things up on bilka.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bilka.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bilka.dk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bilka.dk/get-product
