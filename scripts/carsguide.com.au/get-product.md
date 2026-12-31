# Get CarsGuide car ad

Automatically get CarsGuide car ad on carsguide.com.au. Read one car for sale on carsguide.com.au from its URL or its ad id: price, the price before a reduction and what the price includes (price_note), pictures, condition, odometer, body, engine, fuel, transmission, colours, registration, features, the seller's comments, and the dealer with its place, licence and Google rating (rating and review_count describe the dealer, not the car). A car that is sold keeps its page for a while: availability is then "SOLD" and price is null. An ad that the site has removed fails with the cause not_found.

- Site: carsguide.com.au
- Address: `reduck/carsguide.com.au/get-product`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carsguide.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carsguide.com.au/get-product
```

## Input

- `url` (string, required): The ad's URL, as search-products gives it, or its id alone, e.g. "15446248".

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the ad. price_note says what it includes. Null when the car is sold, for an auction, or when the ad shows no price (POA).
- `coupon` (null, required): Always null: the site has no coupons.
- `images` (array, required)
- `rating` (number | null, required): The dealer's rating on Google, out of 5. Null when the ad shows none.
- `currency` (string | null, required)
- `delivery` (null, required): Always null: the site shows no delivery line.
- `ships_to` (null, required): Always null: an ad names no place of delivery. location is where the car is.
- `condition` (string | null, required): New, Used or Demo.
- `list_price` (number | null, required): The earlier price that the ad strikes through. Null when it strikes none.
- `availability` (string | null, required): The site's stock words: "SOLD", or for a new car "Dealer: New In Stock" or "New: Available to order". Null for a used or demo car on sale, on which the site says nothing.
- `review_count` (integer | null, required): The number of Google reviews of the dealer.
- `shipping_price` (null, required): Always null: the site shows no delivery price.
- `vin` (string | null, optional)
- `doors` (integer | null, optional)
- `seats` (integer | null, optional)
- `seller` (string | null, optional)
- `ad_type` (string | null, optional): The line of the ad on its seller and condition, e.g. "Dealer: Used".
- `features` (object, optional): The features of the car, in the groups of the site.
- `location` (string | null, optional)
- `body_type` (string | null, optional)
- `cylinders` (integer | null, optional)
- `fuel_type` (string | null, optional)
- `drive_type` (string | null, optional)
- `price_note` (string | null, optional): What the price covers, in the site's words: "Drive Away" (all charges included), "Excl. Gov. Charges" (government charges come on top) or "RRP".
- `description` (string | null, optional)
- `odometer_km` (integer | null, optional)
- `registration` (string | null, optional)
- `stock_number` (string | null, optional)
- `transmission` (string | null, optional)
- `engine_litres` (number | null, optional)
- `seller_address` (string | null, optional)
- `seller_licence` (string | null, optional)
- `exterior_colour` (string | null, optional)
- `interior_colour` (string | null, optional)
- `electric_range_km` (number | null, optional)
- `registration_expiry` (string | null, optional): Year-month-day.
- `fuel_consumption_l_per_100km` (number | null, optional)

## FAQ

### What does "Get CarsGuide car ad" do?

Read one car for sale on carsguide.com.au from its URL or its ad id: price, the price before a reduction and what the price includes (price_note), pictures, condition, odometer, body, engine, fuel, transmission, colours, registration, features, the seller's comments, and the dealer with its place, licence and Google rating (rating and review_count describe the dealer, not the car). A car that is sold keeps its page for a while: availability is then "SOLD" and price is null. An ad that the site has removed fails with the cause not_found.

### How do I automatically get CarsGuide car ad on carsguide.com.au?

Ask an AI agent connected to Reduck to run reduck/carsguide.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carsguide.com.au/get-product

### Is there a carsguide.com.au API to get CarsGuide car ad?

You do not need one. "Get CarsGuide car ad" drives the real carsguide.com.au pages in a browser, so it works whether or not carsguide.com.au offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, vin, name, doors, price, seats, coupon, images, rating, seller, ad_type, currency, delivery, features, location, ships_to, body_type, condition, cylinders, fuel_type, drive_type, list_price, price_note, description, odometer_km, availability, registration, review_count, stock_number, transmission, engine_litres, seller_address, seller_licence, shipping_price, exterior_colour, interior_colour, electric_range_km, registration_expiry, fuel_consumption_l_per_100km.

### Do I need to be logged in to carsguide.com.au?

No. It only uses pages of carsguide.com.au that are reachable without signing in.

### Does it change anything on carsguide.com.au, or only read data?

It only reads. It looks things up on carsguide.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carsguide.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carsguide.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carsguide.com.au/get-product
