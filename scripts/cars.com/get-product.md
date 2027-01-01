# Get a car listing on Cars.com

Automatically get a car listing on Cars.com on cars.com. Reads one car for sale on cars.com from its link or its id, as search-products and list_deals return them: name, price in US dollars, the vehicle price and each dealer fee inside it, the last price drop and the price history, the MSRP of a new car, the site's deal rating with its good deal range, pictures, mileage, specification, features, VIN, stock number, vehicle history (title, accidents, owners, recalls), the seller's notes, and the seller with its place, distance, hours, rating and latest reviews. rating and review_count are the seller's: the car's model has its own in model_rating, with owners' reviews. offers lists the manufacturer's cash and financing offers shown for a new car: a dealer's price can already include some of them, as its notes or disclaimer say, so they are not in coupon, which is null. zipCode sets the place the distance is measured from. The page strikes no price and shows no stock or shipping line, so list_price, availability, shipping_price and delivery are null: search-products gives the shipping price of a car that can be shipped. A car without a price has a null price ("Not Priced"). A car that is sold or withdrawn fails with cause "not_found", an unknown ZIP code with "bad_zip".

- Site: cars.com
- Address: `reduck/cars.com/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cars.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cars.com/get-product
```

## Input

- `id` (string, optional): The listing's id, such as 7420fb7a-c041-49d0-a641-b9b800f2b610, when no url is given.
- `url` (string, optional): The listing's link, such as https://www.cars.com/vehicledetail/7420fb7a-c041-49d0-a641-b9b800f2b610/, as search-products returns it.
- `zipCode` (string, optional): US ZIP code of the shopper: the distance to the car is measured from it. Default: Chicago, 60606.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `vin` (string | null, optional)
- `make` (string | null, optional)
- `msrp` (number | null, optional)
- `trim` (string | null, optional)
- `year` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `offers` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `mileage` (string | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `features` (array, optional)
- `location` (string | null, optional)
- `ships_to` (string | null, optional)
- `body_type` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_drop` (string | null, optional)
- `price_text` (string | null, optional)
- `deal_rating` (string | null, optional)
- `description` (string | null, optional)
- `price_notes` (array, optional)
- `availability` (string | null, optional)
- `model_rating` (number | null, optional)
- `review_count` (integer | null, optional)
- `seller_hours` (array, optional)
- `stock_number` (string | null, optional)
- `deal_analysis` (string | null, optional)
- `model_reviews` (array, optional)
- `price_history` (array, optional)
- `seller_address` (string | null, optional)
- `seller_website` (string | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)
- `monthly_payment` (string | null, optional)
- `price_breakdown` (array, optional)
- `vehicle_history` (array, optional)
- `model_recommended` (string | null, optional)
- `dealer_listing_url` (string | null, optional)
- `model_review_count` (integer | null, optional)

## FAQ

### What does "Get a car listing on Cars.com" do?

Reads one car for sale on cars.com from its link or its id, as search-products and list_deals return them: name, price in US dollars, the vehicle price and each dealer fee inside it, the last price drop and the price history, the MSRP of a new car, the site's deal rating with its good deal range, pictures, mileage, specification, features, VIN, stock number, vehicle history (title, accidents, owners, recalls), the seller's notes, and the seller with its place, distance, hours, rating and latest reviews. rating and review_count are the seller's: the car's model has its own in model_rating, with owners' reviews. offers lists the manufacturer's cash and financing offers shown for a new car: a dealer's price can already include some of them, as its notes or disclaimer say, so they are not in coupon, which is null. zipCode sets the place the distance is measured from. The page strikes no price and shows no stock or shipping line, so list_price, availability, shipping_price and delivery are null: search-products gives the shipping price of a car that can be shipped. A car without a price has a null price ("Not Priced"). A car that is sold or withdrawn fails with cause "not_found", an unknown ZIP code with "bad_zip".

### How do I automatically get a car listing on Cars.com on cars.com?

Ask an AI agent connected to Reduck to run reduck/cars.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cars.com/get-product

### Is there a cars.com API to get a car listing on Cars.com?

You do not need one. "Get a car listing on Cars.com" drives the real cars.com pages in a browser, so it works whether or not cars.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, vin, make, msrp, name, trim, year, model, price, badges, coupon, images, offers, rating, seller, mileage, reviews, currency, delivery, features, location, ships_to, body_type, condition, list_price, price_drop, price_text, deal_rating, description, price_notes, availability, model_rating, review_count, seller_hours, stock_number, deal_analysis, model_reviews, price_history, seller_address, seller_website, shipping_price, specifications, monthly_payment, price_breakdown, vehicle_history, model_recommended, dealer_listing_url, model_review_count.

### Do I need to be logged in to cars.com?

No. It only uses pages of cars.com that are reachable without signing in.

### Does it change anything on cars.com, or only read data?

It only reads. It looks things up on cars.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cars.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cars.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cars.com/get-product
