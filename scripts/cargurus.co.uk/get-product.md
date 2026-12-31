# Get a used car listing on CarGurus UK

Automatically get a used car listing on CarGurus UK on cargurus.co.uk. Reads one car listing of cargurus.co.uk from its link or its id: its price, the price before the last drop, deal rating and how far below market it is, pictures, mileage, year, gearbox, fuel, colour, registration date, specification, description, price history, the dealer with its address, phone and rating. A listing that is gone throws an error.

- Site: cargurus.co.uk
- Address: `reduck/cargurus.co.uk/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/get-product
```

## Input

- `id` (string, optional): The listing id, such as 158097812, when no url is given.
- `url` (string, optional): The listing's link, such as https://www.cargurus.co.uk/details/158097812, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `mpg` (string | null, optional)
- `fuel` (string | null, optional)
- `ulez` (string | null, optional)
- `doors` (string | null, optional)
- `price` (number | null, optional)
- `seats` (string | null, optional)
- `coupon` (string | null, optional)
- `engine` (string | null, optional)
- `images` (array, optional)
- `owners` (integer | null, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `mileage` (string | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `location` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `drivetrain` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `deal_rating` (string | null, optional)
- `description` (string | null, optional)
- `seller_type` (string | null, optional)
- `availability` (string | null, optional)
- `below_market` (number | null, optional)
- `market_price` (number | null, optional)
- `review_count` (integer | null, optional)
- `seller_phone` (string | null, optional)
- `transmission` (string | null, optional)
- `battery_range` (string | null, optional)
- `price_history` (array, optional)
- `seller_address` (string | null, optional)
- `shipping_price` (number | null, optional)
- `exterior_colour` (string | null, optional)
- `insurance_group` (string | null, optional)
- `days_on_cargurus` (integer | null, optional)
- `price_before_drop` (number | null, optional)
- `registration_date` (string | null, optional)

## FAQ

### What does "Get a used car listing on CarGurus UK" do?

Reads one car listing of cargurus.co.uk from its link or its id: its price, the price before the last drop, deal rating and how far below market it is, pictures, mileage, year, gearbox, fuel, colour, registration date, specification, description, price history, the dealer with its address, phone and rating. A listing that is gone throws an error.

### How do I automatically get a used car listing on CarGurus UK on cargurus.co.uk?

Ask an AI agent connected to Reduck to run reduck/cargurus.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/get-product

### Is there a cargurus.co.uk API to get a used car listing on CarGurus UK?

You do not need one. "Get a used car listing on CarGurus UK" drives the real cargurus.co.uk pages in a browser, so it works whether or not cargurus.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, mpg, url, fuel, name, ulez, doors, price, seats, coupon, engine, images, owners, rating, seller, mileage, options, currency, delivery, location, ships_to, condition, drivetrain, list_price, price_text, deal_rating, description, seller_type, availability, below_market, market_price, review_count, seller_phone, transmission, battery_range, price_history, seller_address, shipping_price, exterior_colour, insurance_group, days_on_cargurus, price_before_drop, registration_date.

### Do I need to be logged in to cargurus.co.uk?

No. It only uses pages of cargurus.co.uk that are reachable without signing in.

### Does it change anything on cargurus.co.uk, or only read data?

It only reads. It looks things up on cargurus.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.co.uk/get-product
