# Search cars on CarGurus US

Automatically search cars on CarGurus US on cargurus.com. Searches the used or new cars for sale on cargurus.com around a US ZIP code, by free text (make, model, year, body style, color, price, mileage, town) and with the site's filters, sorts and pages of about 22. CarGurus turns the text into filters, given in query_filters. Each car comes with the price its card shows in US dollars, what the card says of dealer fees (dealer_fees: inside the price, none, or not disclosed), the price struck through beside it, CarGurus's deal rating and distance from market value, mileage, picture, specification, options, dealer and location. A car offered with home delivery has a price that already holds the delivery cost to that ZIP code (delivery_cost_included). Some dealers list no price: price is then null. A text in which CarGurus reads no filter, or a search with no match, returns an empty list. Dealer ratings are on the car's own page (get-product).

- Site: cargurus.com
- Address: `reduck/cargurus.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.com/search-products
```

## Input

- `page` (integer, optional): Page of results, up to page_count.
- `sort` (string, optional): Order of the results. Default: the site's own, best match. best_deals exists for used cars only.
- `query` (string, optional): What to look for, in plain words, such as Honda Civic 2020, red hybrid SUV under 30000, or Tesla. Omit to search all cars.
- `endYear` (integer, optional): Newest model year. Replaces a year of query.
- `filters` (array, optional): The site's other filters as key=value, one entry per value, taken from filters of a call with includeFilters: makeModelTrimPaths=m6/d586 (Honda Civic), bodyTypeGroupIds=7 (SUV), fuelTypes=3 (hybrid), dealRatings=GREAT_PRICE, transmissionTypes=MANUAL, wheelSystems=FOUR_WHEEL_DRIVE, colors=RED, newUsed=8 (manufacturer certified), dealerFeesIncluded=true. They replace the same filter set by query.
- `zipCode` (string, optional): US ZIP code of the shopper, such as 94103: the search is around it, and delivered prices are for it. Default: the town named in query, else New York, 10001.
- `distance` (integer, optional): Radius in miles around the ZIP code: 10, 25, 50, 75, 100, 150, 200, 500, or 50000 for nationwide. Default: the site's own for that place.
- `maxPrice` (integer, optional): Highest price, in US dollars.
- `minPrice` (integer, optional): Lowest price, in US dollars.
- `condition` (string, optional): Used cars (certified ones included) or new cars. Default: what query says, else used.
- `startYear` (integer, optional): Oldest model year. Replaces a year of query.
- `maxMileage` (integer, optional): Highest mileage, in miles.
- `minMileage` (integer, optional): Lowest mileage, in miles.
- `includeFilters` (boolean, optional): True also returns the filters of this search, with their keys and values. The models of a make come once the make is chosen.
- `priceDropsOnly` (boolean, optional): Only cars whose price dropped recently.
- `includeDelivery` (boolean, optional): False leaves out the cars from further away that are offered with home delivery.

## Output

- `items` (array, required)
- `currency` (string, required)
- `total_results` (integer, required)
- `url` (string | null, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `filters` (array, optional)
- `message` (string | null, optional)
- `ships_to` (string | null, optional)
- `page_count` (integer, optional)
- `query_filters` (array, optional)

## FAQ

### What does "Search cars on CarGurus US" do?

Searches the used or new cars for sale on cargurus.com around a US ZIP code, by free text (make, model, year, body style, color, price, mileage, town) and with the site's filters, sorts and pages of about 22. CarGurus turns the text into filters, given in query_filters. Each car comes with the price its card shows in US dollars, what the card says of dealer fees (dealer_fees: inside the price, none, or not disclosed), the price struck through beside it, CarGurus's deal rating and distance from market value, mileage, picture, specification, options, dealer and location. A car offered with home delivery has a price that already holds the delivery cost to that ZIP code (delivery_cost_included). Some dealers list no price: price is then null. A text in which CarGurus reads no filter, or a search with no match, returns an empty list. Dealer ratings are on the car's own page (get-product).

### How do I automatically search cars on CarGurus US on cargurus.com?

Ask an AI agent connected to Reduck to run reduck/cargurus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.com/search-products

### Is there a cargurus.com API to search cars on CarGurus US?

You do not need one. "Search cars on CarGurus US" drives the real cargurus.com pages in a browser, so it works whether or not cargurus.com offers an API for this.

### What information do I need to provide?

Optional: page, sort, query, endYear, filters, zipCode, distance, maxPrice, minPrice, condition, startYear, maxMileage, minMileage, includeFilters, priceDropsOnly, includeDelivery.

### What does it return?

It returns url, page, items, title, filters, message, currency, ships_to, page_count, query_filters, total_results.

### Do I need to be logged in to cargurus.com?

No. It only uses pages of cargurus.com that are reachable without signing in.

### Does it change anything on cargurus.com, or only read data?

It only reads. It looks things up on cargurus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.com/search-products
