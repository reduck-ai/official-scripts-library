# Search cars on CarGurus Canada

Automatically search cars on CarGurus Canada on cargurus.ca. Searches the used or new cars for sale on cargurus.ca around a Canadian postal code, in English or French, by text (make, model, year, body style) and with the site's filters, sorts and pages of 24. Each car comes with its price in Canadian dollars, the price struck through beside it, CarGurus's deal rating and distance from market value, mileage, picture, specification, options, dealer and location. A car offered with home delivery has a price that already holds the delivery cost to that postal code (delivery_cost_included). CarGurus has no free text search: its search box turns the text into its first suggestion, given in query_matched, and ignores words it does not know (a price, a town), so pass those as filters. A text without any suggestion, or a search with no match, returns an empty list. Dealer ratings are on the car's own page (get-product).

- Site: cargurus.ca
- Address: `reduck/cargurus.ca/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/search-products
```

## Input

- `lang` (string, optional): Language of the site.
- `page` (integer, optional): Page of 24 cars, up to page_count.
- `sort` (string, optional): Order of the results. Default: the site's own (best match for used cars, lowest price for new ones). best_match and best_deals exist for used cars only.
- `query` (string, optional): Make, model, year or body style, such as Honda Civic 2020, RAV4 or hybrid SUV. CarGurus opens its first suggestion for it (query_matched). Omit to search all cars.
- `endYear` (integer, optional): Newest model year. Replaces a year of query.
- `filters` (array, optional): The site's other filters as key=value, one entry per value, taken from filters of a call with includeFilters: makeModelTrimPaths=m6/d586 (Honda Civic), bodyTypeGroupIds=7 (SUV), fuelTypes=3 (hybrid), dealRatings=GREAT_PRICE, transmissionTypes=MANUAL, wheelSystems=FOUR_WHEEL_DRIVE, colors=RED, newUsed=8 (manufacturer certified), daysOnMarketMax=30. They replace the same filter set by query.
- `zipCode` (string, optional): Full Canadian postal code of the shopper, such as H2X 1Y4: the search is around it, and delivered prices are for it. Default: Toronto, M5V 2T6.
- `distance` (integer, optional): Radius in kilometres around the postal code: 25, 50, 75, 100, 250, 500, or 50000 for nationwide. Default: the site's own for that place.
- `maxPrice` (integer, optional): Highest price, in Canadian dollars.
- `minPrice` (integer, optional): Lowest price, in Canadian dollars.
- `condition` (string, optional): Used cars (certified ones included) or new cars.
- `startYear` (integer, optional): Oldest model year. Replaces a year of query.
- `maxMileage` (integer, optional): Highest mileage, in kilometres.
- `minMileage` (integer, optional): Lowest mileage, in kilometres.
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
- `suggestions` (array, optional)
- `query_matched` (string | null, optional)

## FAQ

### What does "Search cars on CarGurus Canada" do?

Searches the used or new cars for sale on cargurus.ca around a Canadian postal code, in English or French, by text (make, model, year, body style) and with the site's filters, sorts and pages of 24. Each car comes with its price in Canadian dollars, the price struck through beside it, CarGurus's deal rating and distance from market value, mileage, picture, specification, options, dealer and location. A car offered with home delivery has a price that already holds the delivery cost to that postal code (delivery_cost_included). CarGurus has no free text search: its search box turns the text into its first suggestion, given in query_matched, and ignores words it does not know (a price, a town), so pass those as filters. A text without any suggestion, or a search with no match, returns an empty list. Dealer ratings are on the car's own page (get-product).

### How do I automatically search cars on CarGurus Canada on cargurus.ca?

Ask an AI agent connected to Reduck to run reduck/cargurus.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/search-products

### Is there a cargurus.ca API to search cars on CarGurus Canada?

You do not need one. "Search cars on CarGurus Canada" drives the real cargurus.ca pages in a browser, so it works whether or not cargurus.ca offers an API for this.

### What information do I need to provide?

Optional: lang, page, sort, query, endYear, filters, zipCode, distance, maxPrice, minPrice, condition, startYear, maxMileage, minMileage, includeFilters, priceDropsOnly, includeDelivery.

### What does it return?

It returns url, page, items, title, filters, message, currency, ships_to, page_count, suggestions, query_matched, total_results.

### Do I need to be logged in to cargurus.ca?

No. It only uses pages of cargurus.ca that are reachable without signing in.

### Does it change anything on cargurus.ca, or only read data?

It only reads. It looks things up on cargurus.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.ca/search-products
