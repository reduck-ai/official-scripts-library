# Search CarsGuide cars for sale

Automatically search CarsGuide cars for sale on carsguide.com.au. Search the new, used and demo cars for sale in Australia on carsguide.com.au, with a query in plain words as its search box takes it (a make and model, a colour, a body type, a price limit, a place: "Toyota Corolla under 30k", "automatic SUV in NSW"), the site's filters and sort orders. Returns one page of ads (26 a page) with their price, the price before a reduction, what the price includes (price_note), odometer, seller, place and pictures, plus the total and the page of the search on the site. applied_filters gives how the site understood the query: it can take an unknown word for a car, so check it. Filters given as args replace those of the query. zipCode (an Australian postcode) keeps the ads within radius_km of it. When the site understands nothing in the query, items is empty and message gives its words. The site refuses some long queries: the run then fails with the cause query_refused, and a shorter query with the rest as filters works.

- Site: carsguide.com.au
- Address: `reduck/carsguide.com.au/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carsguide.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carsguide.com.au/search-products
```

## Input

- `query` (string, required): What to search, in plain words, e.g. "Toyota Corolla under 30k" or "Black Mazda CX-5 from 2017". A colour, a feature, a state or a town can be part of it.
- `fuel` (array, optional): The Fuels / Electric filter: any of these.
- `page` (integer, optional): Page of results, 26 ads a page.
- `sort` (string, optional): The site's sort orders. distance is from the postcode, else from where the browser is.
- `limit` (integer, optional): The most ads to return from the page.
- `zipCode` (string, optional): An Australian postcode, e.g. "2000": only the ads within radius_km of it, with their distance from it. It replaces a place in the query.
- `year_max` (integer, optional): Newest build year.
- `year_min` (integer, optional): Oldest build year.
- `body_type` (array, optional): The Body Type filter: any of these.
- `condition` (array, optional): The Condition filter: any of these. All when omitted.
- `price_max` (integer, optional): Highest price, in Australian dollars.
- `price_min` (integer, optional): Lowest price, in Australian dollars.
- `radius_km` (integer, optional): The radius around zipCode, as the site offers it. Not used without zipCode.
- `seats_max` (integer, optional): Most seats.
- `seats_min` (integer, optional): Fewest seats.
- `drive_type` (array, optional): The Drive Type filter: any of these.
- `odometer_max` (integer, optional): Most kilometres.
- `odometer_min` (integer, optional): Fewest kilometres.
- `transmission` (string, optional): The Transmission filter.

## Output

- `url` (string | null, required): The page the site opens for the query alone, without the filters given as args. Null when the site understood nothing in the query.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `message` (string | null, required): The site's words when it finds nothing. Null when there are results.
- `currency` (string, required): The currency of every price.
- `has_next_page` (boolean, required)
- `applied_filters` (object, required): The filters of the search as the site applied them: how it understood the query, with the args.

## FAQ

### What does "Search CarsGuide cars for sale" do?

Search the new, used and demo cars for sale in Australia on carsguide.com.au, with a query in plain words as its search box takes it (a make and model, a colour, a body type, a price limit, a place: "Toyota Corolla under 30k", "automatic SUV in NSW"), the site's filters and sort orders. Returns one page of ads (26 a page) with their price, the price before a reduction, what the price includes (price_note), odometer, seller, place and pictures, plus the total and the page of the search on the site. applied_filters gives how the site understood the query: it can take an unknown word for a car, so check it. Filters given as args replace those of the query. zipCode (an Australian postcode) keeps the ads within radius_km of it. When the site understands nothing in the query, items is empty and message gives its words. The site refuses some long queries: the run then fails with the cause query_refused, and a shorter query with the rest as filters works.

### How do I automatically search CarsGuide cars for sale on carsguide.com.au?

Ask an AI agent connected to Reduck to run reduck/carsguide.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carsguide.com.au/search-products

### Is there a carsguide.com.au API to search CarsGuide cars for sale?

You do not need one. "Search CarsGuide cars for sale" drives the real carsguide.com.au pages in a browser, so it works whether or not carsguide.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: fuel, page, sort, limit, zipCode, year_max, year_min, body_type, condition, price_max, price_min, radius_km, seats_max, seats_min, drive_type, odometer_max, odometer_min, transmission.

### What does it return?

It returns url, page, items, query, total, message, currency, has_next_page, applied_filters.

### Do I need to be logged in to carsguide.com.au?

No. It only uses pages of carsguide.com.au that are reachable without signing in.

### Does it change anything on carsguide.com.au, or only read data?

It only reads. It looks things up on carsguide.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carsguide.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carsguide.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carsguide.com.au/search-products
