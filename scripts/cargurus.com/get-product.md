# Get a car listing on CarGurus US

Automatically get a car listing on CarGurus US on cargurus.com. Reads one car listing of cargurus.com from its link or its id: price in US dollars, what the page says of dealer fees and each fee, the earlier price struck through beside it, price history, deal rating, market value and how far the price is from it, MSRP of a new car, pictures, mileage, VIN, specification, vehicle history (owners, accidents, reported issues), safety ratings, options, description, and the dealer with its address, phone, hours and rating (rating and review_count are the dealer's). Some dealers deliver: with a ZIP code, the price is then the delivered one, as the page shows it, with the cost inside it in delivery_cost_included and the place in ships_to. A link from search-products keeps the way that search offered the car (delivered or collected); an id with a ZIP code asks for delivery first. Without delivery, the car is collected at the dealer and ships_to is null. The monthly payment estimate of the page is not returned. A listing with no price has a null price. A car that is sold or withdrawn fails with cause "not_found".

- Site: cargurus.com
- Address: `reduck/cargurus.com/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.com/get-product
```

## Input

- `id` (string, optional): The listing's id, such as 465348684, when no url is given.
- `url` (string, optional): The listing's link, such as https://www.cargurus.com/details/465348684, as search-products returns it.
- `zipCode` (string, optional): US ZIP code of the shopper, such as 94103: the delivered price is for it. Default: the one of the link, if any.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `vin` (string | null, optional)
- `fees` (array, optional)
- `fuel` (string | null, optional)
- `make` (string | null, optional)
- `msrp` (number | null, optional)
- `trim` (string | null, optional)
- `year` (integer | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional)
- `saves` (integer | null, optional)
- `coupon` (string | null, optional)
- `engine` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `mileage` (string | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `distance` (string | null, optional)
- `location` (string | null, optional)
- `ships_to` (string | null, optional)
- `body_type` (string | null, optional)
- `condition` (string | null, optional)
- `disclaimer` (string | null, optional)
- `drivetrain` (string | null, optional)
- `horsepower` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `deal_rating` (string | null, optional)
- `dealer_fees` (string | null, optional)
- `description` (string | null, optional)
- `seller_type` (string | null, optional)
- `above_market` (number | null, optional)
- `availability` (string | null, optional)
- `below_market` (number | null, optional)
- `market_value` (number | null, optional)
- `measurements` (array, optional)
- `review_count` (integer | null, optional)
- `seller_hours` (array, optional)
- `seller_phone` (string | null, optional)
- `stock_number` (string | null, optional)
- `transmission` (string | null, optional)
- `battery_range` (string | null, optional)
- `price_history` (array, optional)
- `searched_near` (string | null, optional)
- `days_at_dealer` (integer | null, optional)
- `exterior_color` (string | null, optional)
- `fuel_tank_size` (string | null, optional)
- `history_issues` (array | null, optional)
- `interior_color` (string | null, optional)
- `listing_status` (string | null, optional)
- `safety_ratings` (array, optional)
- `seller_address` (string | null, optional)
- `seller_website` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the price already includes home delivery (delivery_cost_included), null when the car is collected at the dealer.
- `previous_owners` (integer | null, optional)
- `safety_features` (array, optional)
- `days_on_cargurus` (integer | null, optional)
- `no_rating_reason` (string | null, optional)
- `fuel_economy_city` (string | null, optional)
- `price_before_fees` (number | null, optional)
- `accidents_reported` (integer | null, optional)
- `return_window_days` (integer | null, optional)
- `fuel_economy_highway` (string | null, optional)
- `fuel_economy_combined` (string | null, optional)
- `delivery_cost_included` (number | null, optional)

## FAQ

### What does "Get a car listing on CarGurus US" do?

Reads one car listing of cargurus.com from its link or its id: price in US dollars, what the page says of dealer fees and each fee, the earlier price struck through beside it, price history, deal rating, market value and how far the price is from it, MSRP of a new car, pictures, mileage, VIN, specification, vehicle history (owners, accidents, reported issues), safety ratings, options, description, and the dealer with its address, phone, hours and rating (rating and review_count are the dealer's). Some dealers deliver: with a ZIP code, the price is then the delivered one, as the page shows it, with the cost inside it in delivery_cost_included and the place in ships_to. A link from search-products keeps the way that search offered the car (delivered or collected); an id with a ZIP code asks for delivery first. Without delivery, the car is collected at the dealer and ships_to is null. The monthly payment estimate of the page is not returned. A listing with no price has a null price. A car that is sold or withdrawn fails with cause "not_found".

### How do I automatically get a car listing on CarGurus US on cargurus.com?

Ask an AI agent connected to Reduck to run reduck/cargurus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.com/get-product

### Is there a cargurus.com API to get a car listing on CarGurus US?

You do not need one. "Get a car listing on CarGurus US" drives the real cargurus.com pages in a browser, so it works whether or not cargurus.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, vin, fees, fuel, make, msrp, name, trim, year, model, price, saves, coupon, engine, images, rating, seller, mileage, options, currency, delivery, distance, location, ships_to, body_type, condition, disclaimer, drivetrain, horsepower, list_price, price_text, deal_rating, dealer_fees, description, seller_type, above_market, availability, below_market, market_value, measurements, review_count, seller_hours, seller_phone, stock_number, transmission, battery_range, price_history, searched_near, days_at_dealer, exterior_color, fuel_tank_size, history_issues, interior_color, listing_status, safety_ratings, seller_address, seller_website, shipping_price, previous_owners, safety_features, days_on_cargurus, no_rating_reason, fuel_economy_city, price_before_fees, accidents_reported, return_window_days, fuel_economy_highway, fuel_economy_combined, delivery_cost_included.

### Do I need to be logged in to cargurus.com?

No. It only uses pages of cargurus.com that are reachable without signing in.

### Does it change anything on cargurus.com, or only read data?

It only reads. It looks things up on cargurus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.com/get-product
