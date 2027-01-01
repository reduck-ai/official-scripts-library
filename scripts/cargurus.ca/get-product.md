# Get a car listing on CarGurus Canada

Automatically get a car listing on CarGurus Canada on cargurus.ca. Reads one car listing of cargurus.ca from its link or its id: price in Canadian dollars, the earlier price struck through beside it, price history, deal rating, market value and how far the price is from it, pictures, mileage, VIN, specification, safety ratings, options, description, and the dealer with its address, phone and rating (rating and review_count are the dealer's). Some dealers deliver: with a postal code, the price is then the delivered one, as the page shows it, with the cost inside it in delivery_cost_included and the place in ships_to. A link from search-products keeps the way that search offered the car (delivered or collected); an id with a postal code asks for delivery first. Without delivery, the car is collected at the dealer and ships_to is null. The warranty line and the monthly payment estimate of the page are not returned. A car that is sold or withdrawn fails with cause "not_found".

- Site: cargurus.ca
- Address: `reduck/cargurus.ca/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/get-product
```

## Input

- `id` (string, optional): The listing's id, such as 466319057, when no url is given.
- `url` (string, optional): The listing's link, such as https://www.cargurus.ca/details/466319057, as search-products returns it.
- `lang` (string, optional): Language of the site. Default: the one of the link, else English.
- `zipCode` (string, optional): Full Canadian postal code of the shopper, such as H2X 1Y4: the delivered price is for it. Default: the one of the link, if any.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `vin` (string | null, optional)
- `fuel` (string | null, optional)
- `make` (string | null, optional)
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
- `drivetrain` (string | null, optional)
- `horsepower` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `deal_rating` (string | null, optional)
- `description` (string | null, optional)
- `seller_type` (string | null, optional)
- `above_market` (number | null, optional)
- `availability` (string | null, optional)
- `below_market` (number | null, optional)
- `market_value` (number | null, optional)
- `measurements` (array, optional)
- `review_count` (integer | null, optional)
- `seller_phone` (string | null, optional)
- `stock_number` (string | null, optional)
- `transmission` (string | null, optional)
- `battery_range` (string | null, optional)
- `price_history` (array, optional)
- `days_at_dealer` (integer | null, optional)
- `fuel_tank_size` (string | null, optional)
- `listing_status` (string | null, optional)
- `safety_ratings` (array, optional)
- `seller_address` (string | null, optional)
- `seller_website` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the price already includes home delivery (delivery_cost_included), null when the car is collected at the dealer.
- `exterior_colour` (string | null, optional)
- `interior_colour` (string | null, optional)
- `safety_features` (array, optional)
- `days_on_cargurus` (integer | null, optional)
- `fuel_economy_city` (string | null, optional)
- `return_window_days` (integer | null, optional)
- `fuel_economy_highway` (string | null, optional)
- `fuel_economy_combined` (string | null, optional)
- `delivery_cost_included` (number | null, optional)

## FAQ

### What does "Get a car listing on CarGurus Canada" do?

Reads one car listing of cargurus.ca from its link or its id: price in Canadian dollars, the earlier price struck through beside it, price history, deal rating, market value and how far the price is from it, pictures, mileage, VIN, specification, safety ratings, options, description, and the dealer with its address, phone and rating (rating and review_count are the dealer's). Some dealers deliver: with a postal code, the price is then the delivered one, as the page shows it, with the cost inside it in delivery_cost_included and the place in ships_to. A link from search-products keeps the way that search offered the car (delivered or collected); an id with a postal code asks for delivery first. Without delivery, the car is collected at the dealer and ships_to is null. The warranty line and the monthly payment estimate of the page are not returned. A car that is sold or withdrawn fails with cause "not_found".

### How do I automatically get a car listing on CarGurus Canada on cargurus.ca?

Ask an AI agent connected to Reduck to run reduck/cargurus.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/get-product

### Is there a cargurus.ca API to get a car listing on CarGurus Canada?

You do not need one. "Get a car listing on CarGurus Canada" drives the real cargurus.ca pages in a browser, so it works whether or not cargurus.ca offers an API for this.

### What information do I need to provide?

Optional: id, url, lang, zipCode.

### What does it return?

It returns id, url, vin, fuel, make, name, trim, year, model, price, saves, coupon, engine, images, rating, seller, mileage, options, currency, delivery, distance, location, ships_to, body_type, condition, drivetrain, horsepower, list_price, price_text, deal_rating, description, seller_type, above_market, availability, below_market, market_value, measurements, review_count, seller_phone, stock_number, transmission, battery_range, price_history, days_at_dealer, fuel_tank_size, listing_status, safety_ratings, seller_address, seller_website, shipping_price, exterior_colour, interior_colour, safety_features, days_on_cargurus, fuel_economy_city, return_window_days, fuel_economy_highway, fuel_economy_combined, delivery_cost_included.

### Do I need to be logged in to cargurus.ca?

No. It only uses pages of cargurus.ca that are reachable without signing in.

### Does it change anything on cargurus.ca, or only read data?

It only reads. It looks things up on cargurus.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.ca/get-product
