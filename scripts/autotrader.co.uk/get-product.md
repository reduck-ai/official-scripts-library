# Get an Autotrader UK car advert

Automatically get an Autotrader UK car advert on autotrader.co.uk. Read one car advert of Autotrader UK from its URL or its advert id (as search-products gives): title and version, price in pounds, Autotrader's price rating against the market, all pictures and videos, key specification (mileage, registration, fuel, body, engine, gearbox, doors, seats, colour), the seller's description, vehicle history and MOT, stock and reservation status, home delivery and its cost, and the seller (dealer or private) with location, phone and rating. An advert that is gone sends the browser back to the search and fails with cause "not_found". When Autotrader refuses this browser, the run fails with cause "blocked": run it again on another browser, from the United Kingdom.

- Site: autotrader.co.uk
- Address: `reduck/autotrader.co.uk/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autotrader.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/get-product
```

## Input

- `url` (string, required): The advert's URL, e.g. https://www.autotrader.co.uk/car-details/202612048474745, or its advert id alone (202612048474745).

## Output

- `url` (string, required)
- `name` (string, required): The advert's title and its version, as the page writes them.
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): The dealer's rating out of 5. Null for a private seller.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line and its cost, e.g. "Delivery available - Free".
- `advert_id` (string, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line of the advert, e.g. "Available to reserve". Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery costs, 0 when the page says it is free. Null when the seller offers no delivery or shows no cost.
- `mot` (string | null, optional)
- `title` (string, optional)
- `seller` (object, optional)
- `videos` (array, optional)
- `history` (array, optional)
- `mileage` (string | null, optional)
- `subtitle` (string | null, optional)
- `strapline` (string | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `registration` (string | null, optional)
- `history_check` (string | null, optional)
- `price_indicator` (string | null, optional): Autotrader's price rating, e.g. "Great price".
- `price_comparison` (string | null, optional): e.g. "£139 below market average".
- `key_specification` (array, optional)

## FAQ

### What does "Get an Autotrader UK car advert" do?

Read one car advert of Autotrader UK from its URL or its advert id (as search-products gives): title and version, price in pounds, Autotrader's price rating against the market, all pictures and videos, key specification (mileage, registration, fuel, body, engine, gearbox, doors, seats, colour), the seller's description, vehicle history and MOT, stock and reservation status, home delivery and its cost, and the seller (dealer or private) with location, phone and rating. An advert that is gone sends the browser back to the search and fails with cause "not_found". When Autotrader refuses this browser, the run fails with cause "blocked": run it again on another browser, from the United Kingdom.

### How do I automatically get an Autotrader UK car advert on autotrader.co.uk?

Ask an AI agent connected to Reduck to run reduck/autotrader.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/get-product

### Is there a autotrader.co.uk API to get an Autotrader UK car advert?

You do not need one. "Get an Autotrader UK car advert" drives the real autotrader.co.uk pages in a browser, so it works whether or not autotrader.co.uk offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns mot, url, name, price, title, images, rating, seller, videos, history, mileage, currency, delivery, subtitle, advert_id, condition, strapline, price_text, description, availability, registration, review_count, history_check, shipping_price, price_indicator, price_comparison, key_specification.

### Do I need to be logged in to autotrader.co.uk?

No. It only uses pages of autotrader.co.uk that are reachable without signing in.

### Does it change anything on autotrader.co.uk, or only read data?

It only reads. It looks things up on autotrader.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autotrader.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autotrader.co.uk/get-product
