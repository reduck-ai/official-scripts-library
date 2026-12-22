# Search used cars on CarGurus UK

Automatically search used cars on CarGurus UK on cargurus.co.uk. Searches the used cars listed on cargurus.co.uk, with the site's filters (make or model ids, postcode and radius, price, year, mileage, body style, fuel, gearbox, deal rating, colour, recent price drops), its sorts and its pages of 24. Each car comes with its price, deal rating, mileage, picture, location and dealer. A search with no match returns an empty list. The make ids to filter by come back in every search.

- Site: cargurus.co.uk
- Address: `reduck/cargurus.co.uk/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/search-products
```

## Input

- `zip` (string, optional): Same as zipCode, kept for earlier callers.
- `page` (integer, optional): Page of 24 results, from 1.
- `colors` (array, optional): Exterior colours: WHITE, GRAY, BLACK, BLUE, RED, SILVER, GOLD…
- `endYear` (integer, optional): Newest model year.
- `zipCode` (string, optional): UK postcode where the shopper is, such as M1 1AE: the search is around it. Without it, CarGurus picks the place.
- `distance` (integer, optional): Radius in miles around the postcode: 10, 25, 50, 75, 100, 150, 200, 500, or 50000 for nationwide.
- `maxPrice` (integer, optional): Highest price in pounds.
- `minPrice` (integer, optional): Lowest price in pounds.
- `sortType` (string, optional): Sort order, with sortDirection.
- `fuelTypes` (array, optional): Fuel types: 0 Diesel, and the other ids of the site.
- `startYear` (integer, optional): Oldest model year.
- `maxMileage` (integer, optional): Highest mileage in miles.
- `minMileage` (integer, optional)
- `dealRatings` (array, optional): Deal ratings: 1 Great Deal, and the other ids of the site.
- `sortDirection` (string, optional)
- `priceDropsOnly` (boolean, optional): Only listings whose price dropped recently.
- `bodyTypeGroupIds` (array, optional): Body styles: 0 Coupe, 1 Convertible, 3 Hatchback, 7 SUV/Crossover, and the other ids of the site.
- `transmissionTypes` (array, optional): AUTOMATIC or MANUAL.
- `makeModelTrimPaths` (array, optional): Make, model or trim ids to search, such as m254 (Audi) or d6230 (Audi Q4 E-Tron). The makes and their ids come back in `makes` of any search.

## Output

- `items` (array, required)
- `currency` (string, required)
- `page` (integer, optional)
- `makes` (array, optional)
- `title` (string | null, optional)
- `page_count` (integer, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Search used cars on CarGurus UK" do?

Searches the used cars listed on cargurus.co.uk, with the site's filters (make or model ids, postcode and radius, price, year, mileage, body style, fuel, gearbox, deal rating, colour, recent price drops), its sorts and its pages of 24. Each car comes with its price, deal rating, mileage, picture, location and dealer. A search with no match returns an empty list. The make ids to filter by come back in every search.

### How do I automatically search used cars on CarGurus UK on cargurus.co.uk?

Ask an AI agent connected to Reduck to run reduck/cargurus.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/search-products

### Is there a cargurus.co.uk API to search used cars on CarGurus UK?

You do not need one. "Search used cars on CarGurus UK" drives the real cargurus.co.uk pages in a browser, so it works whether or not cargurus.co.uk offers an API for this.

### What information do I need to provide?

Optional: zip, page, colors, endYear, zipCode, distance, maxPrice, minPrice, sortType, fuelTypes, startYear, maxMileage, minMileage, dealRatings, sortDirection, priceDropsOnly, bodyTypeGroupIds, transmissionTypes, makeModelTrimPaths.

### What does it return?

It returns page, items, makes, title, currency, page_count, total_results.

### Do I need to be logged in to cargurus.co.uk?

No. It only uses pages of cargurus.co.uk that are reachable without signing in.

### Does it change anything on cargurus.co.uk, or only read data?

It only reads. It looks things up on cargurus.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.co.uk/search-products
