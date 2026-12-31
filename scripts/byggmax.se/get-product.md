# Get Byggmax Sweden product

Automatically get Byggmax Sweden product on byggmax.se. Fetch one product of byggmax.se, the Swedish building materials and DIY store, from its link (as Search Byggmax Sweden products returns it). Returns name, article number, brand, pictures, price and earlier price in SEK, last day of the offer, badges, price of a package for goods sold by measure, rating on 5, review count and the first reviews, variants (such as pack sizes or colours) with their article number and price, breadcrumb, description, technical data and documents. coupon is the offer for who buys several, in the page's words, such as "3 för 2" or "Pris per pall (60st): 6 343,80 kr" for a full pallet; price is without it. Without zipCode a pallet offer is only "Pallpris". zipCode sets the shopper's place as the site does: it returns the online stock line, when the goods are expected to leave the warehouse (delivery), and the name, stock line and pickup line of the Byggmax store of that place; ships_to names the postcode. Without zipCode the site gives no stock and no delivery line, so these fields are null. availability is the stock line of the store when the store has the product, else the online one. The page gives no delivery cost, which the site states at checkout, so shipping_price is null. A link with no product fails with an error that says so. Texts are in Swedish.

- Site: byggmax.se
- Address: `reduck/byggmax.se/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/byggmax.se/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/byggmax.se/get-product
```

## Input

- `url` (string, required): The product's page on byggmax.se, or its path (/skruvdragare-18v-2x15ah-p421501).
- `zipCode` (string, optional): A Swedish postcode, for example 11432, for the stock, the delivery and the store of that place.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, per price_unit when it has one, without the coupon.
- `coupon` (string | null, required): What to buy to pay less than price, in the page's words: "3 för 2" (3 for the price of 2), "10 för 199" (10 for 199 SEK), "Pris per pall (60st): 6 343,80 kr" (the price of a full pallet). Without zipCode a pallet offer is only "Pallpris", as its number of items depends on the store. Null when the page shows no such offer.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The postcode the page names for its delivery, or the store it names when it shows no delivery.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `store` (object | null, optional): Null when no postcode is set, or when the product is sold online only.
- `badges` (array, optional)
- `lengths` (array, optional): For timber sold by length: the lengths in stock in the store.
- `reviews` (array | null, optional): The first reviews of the page. Null when they could not be read.
- `subtitle` (string | null, optional)
- `variants` (array, optional)
- `documents` (array, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_unit` (string | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `member_price` (boolean, optional)
- `back_in_stock` (string | null, optional)
- `package_price` (string | null, optional)
- `price_valid_to` (string | null, optional)
- `purchase_option` (string | null, optional)
- `online_availability` (string | null, optional)
- `lowest_price_30_days` (string | null, optional)

## FAQ

### What does "Get Byggmax Sweden product" do?

Fetch one product of byggmax.se, the Swedish building materials and DIY store, from its link (as Search Byggmax Sweden products returns it). Returns name, article number, brand, pictures, price and earlier price in SEK, last day of the offer, badges, price of a package for goods sold by measure, rating on 5, review count and the first reviews, variants (such as pack sizes or colours) with their article number and price, breadcrumb, description, technical data and documents. coupon is the offer for who buys several, in the page's words, such as "3 för 2" or "Pris per pall (60st): 6 343,80 kr" for a full pallet; price is without it. Without zipCode a pallet offer is only "Pallpris". zipCode sets the shopper's place as the site does: it returns the online stock line, when the goods are expected to leave the warehouse (delivery), and the name, stock line and pickup line of the Byggmax store of that place; ships_to names the postcode. Without zipCode the site gives no stock and no delivery line, so these fields are null. availability is the stock line of the store when the store has the product, else the online one. The page gives no delivery cost, which the site states at checkout, so shipping_price is null. A link with no product fails with an error that says so. Texts are in Swedish.

### How do I automatically get Byggmax Sweden product on byggmax.se?

Ask an AI agent connected to Reduck to run reduck/byggmax.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/byggmax.se/get-product

### Is there a byggmax.se API to get Byggmax Sweden product?

You do not need one. "Get Byggmax Sweden product" drives the real byggmax.se pages in a browser, so it works whether or not byggmax.se offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, sku, url, name, brand, price, store, badges, coupon, images, rating, lengths, reviews, currency, delivery, ships_to, subtitle, variants, condition, documents, attributes, breadcrumb, list_price, price_unit, description, price_label, availability, member_price, review_count, back_in_stock, package_price, price_valid_to, shipping_price, purchase_option, online_availability, lowest_price_30_days.

### Do I need to be logged in to byggmax.se?

No. It only uses pages of byggmax.se that are reachable without signing in.

### Does it change anything on byggmax.se, or only read data?

It only reads. It looks things up on byggmax.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/byggmax.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/byggmax.se/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/byggmax.se/get-product
