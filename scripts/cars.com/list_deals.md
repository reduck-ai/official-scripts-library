# List car deals on Cars.com

Automatically list car deals on Cars.com on cars.com. Lists the cars of cars.com sold below their earlier price or below the market, around a US ZIP code, one page of results at a time. Cars.com has no sale page, so the places come from its listings, and tabs gives them: price-drops (used cars whose card shows a price drop, the default), new-car-price-drops, great-deals and good-deals (the site's own deal ratings, for a price under that of similar cars). On the two price drop tabs, a page of 24 results gives only its reduced cars, so fewer than 24, and can give none: go on while has_next_page is true. Each car comes with its price in US dollars, the amount of its last price drop, the MSRP of a new car, the deal rating, mileage, pictures, VIN, seller, the seller's rating and location. The site shows the amount of a drop, not a struck price, so list_price is null: get-product gives the price history. Takes a make, a model, a price range, a radius and the site's sorts. No match returns an empty list.

- Site: cars.com
- Address: `reduck/cars.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cars.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cars.com/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs: price-drops, new-car-price-drops, great-deals or good-deals.
- `make` (string, optional): A make by its id, such as honda or land_rover: a value of makes in the filters of search-products.
- `page` (integer, optional): Page of 24 results, up to page_count.
- `sort` (string, optional): Order of the results.
- `model` (string, optional): A model by its id, such as honda-civic: a value of models in the filters of search-products.
- `zipCode` (string, optional): US ZIP code to search around. Default: Chicago, 60606.
- `distance` (integer, optional): Radius in miles around the ZIP code; 9999 is nationwide. Default: the site's own.
- `maxPrice` (integer, optional): Highest price, in US dollars.
- `minPrice` (integer, optional): Lowest price, in US dollars.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `currency` (string, optional)
- `ships_to` (string | null, optional)
- `page_count` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional): Cars in the listing read, reduced or not. The site stops counting at 10000.

## FAQ

### What does "List car deals on Cars.com" do?

Lists the cars of cars.com sold below their earlier price or below the market, around a US ZIP code, one page of results at a time. Cars.com has no sale page, so the places come from its listings, and tabs gives them: price-drops (used cars whose card shows a price drop, the default), new-car-price-drops, great-deals and good-deals (the site's own deal ratings, for a price under that of similar cars). On the two price drop tabs, a page of 24 results gives only its reduced cars, so fewer than 24, and can give none: go on while has_next_page is true. Each car comes with its price in US dollars, the amount of its last price drop, the MSRP of a new car, the deal rating, mileage, pictures, VIN, seller, the seller's rating and location. The site shows the amount of a drop, not a struck price, so list_price is null: get-product gives the price history. Takes a make, a model, a price range, a radius and the site's sorts. No match returns an empty list.

### How do I automatically list car deals on Cars.com on cars.com?

Ask an AI agent connected to Reduck to run reduck/cars.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cars.com/list_deals

### Is there a cars.com API to list car deals on Cars.com?

You do not need one. "List car deals on Cars.com" drives the real cars.com pages in a browser, so it works whether or not cars.com offers an API for this.

### What information do I need to provide?

Optional: tab, make, page, sort, model, zipCode, distance, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, ships_to, page_count, has_next_page, total_results.

### Do I need to be logged in to cars.com?

No. It only uses pages of cars.com that are reachable without signing in.

### Does it change anything on cars.com, or only read data?

It only reads. It looks things up on cars.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cars.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cars.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cars.com/list_deals
