# Search Autotrader UK cars

Automatically search Autotrader UK cars on autotrader.co.uk. Search the used and new cars for sale on Autotrader UK, by free text, make and model, price range and any of the site's other filters (fuel type, body type, gearbox, year, mileage, distance...), around a UK postcode, with the site's sort orders. Returns one page of results (about 25 adverts) with their advert id, name, price in pounds, pictures, mileage, registration, Autotrader's price rating, location, seller type and dealer rating, plus the total count and has_next_page. Promoted and featured adverts are included and marked sponsored. A search with no match returns an empty list. When Autotrader refuses this browser, the run fails with cause "blocked": run it again on another browser, from the United Kingdom.

- Site: autotrader.co.uk
- Address: `reduck/autotrader.co.uk/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autotrader.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/search-products
```

## Input

- `make` (string, optional): Make as Autotrader names it, e.g. "BMW", "Volkswagen".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (default), price_asc, price_desc, distance, mileage (lowest first), year_dsc (newest), year_asc (oldest), most_recent (most recently listed).
- `model` (string, optional): Model as Autotrader names it, e.g. "3 Series", "Golf". Needs make.
- `query` (string, optional): Free-text keywords, as typed in Autotrader's keyword box, e.g. "bmw 3 series m sport".
- `filters` (object, optional): Other Autotrader filters, by their name in the site's search address, each a value or a list of values, e.g. {"fuel_type": "Diesel", "transmission": "Automatic", "body_type": ["Estate", "SUV"], "min_year_manufactured": "2020", "max_mileage": "60000", "distance": "50", "seller_type": "private", "colour": "Black", "year_manufactured": "new"}.
- `postcode` (string, optional): UK postcode that distances and the distance filter are measured from.
- `max_price` (integer, optional): Maximum price in pounds.
- `min_price` (integer, optional): Minimum price in pounds.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `currency` (string, required): GBP: every price is in pounds.
- `has_next_page` (boolean, required)
- `page_count` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Autotrader UK cars" do?

Search the used and new cars for sale on Autotrader UK, by free text, make and model, price range and any of the site's other filters (fuel type, body type, gearbox, year, mileage, distance...), around a UK postcode, with the site's sort orders. Returns one page of results (about 25 adverts) with their advert id, name, price in pounds, pictures, mileage, registration, Autotrader's price rating, location, seller type and dealer rating, plus the total count and has_next_page. Promoted and featured adverts are included and marked sponsored. A search with no match returns an empty list. When Autotrader refuses this browser, the run fails with cause "blocked": run it again on another browser, from the United Kingdom.

### How do I automatically search Autotrader UK cars on autotrader.co.uk?

Ask an AI agent connected to Reduck to run reduck/autotrader.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/search-products

### Is there a autotrader.co.uk API to search Autotrader UK cars?

You do not need one. "Search Autotrader UK cars" drives the real autotrader.co.uk pages in a browser, so it works whether or not autotrader.co.uk offers an API for this.

### What information do I need to provide?

Optional: make, page, sort, model, query, filters, postcode, max_price, min_price.

### What does it return?

It returns url, page, items, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to autotrader.co.uk?

No. It only uses pages of autotrader.co.uk that are reachable without signing in.

### Does it change anything on autotrader.co.uk, or only read data?

It only reads. It looks things up on autotrader.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autotrader.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autotrader.co.uk/search-products
