# Search cars on Cars.com

Automatically search cars on Cars.com on cars.com. Searches the new, used and certified cars for sale on cars.com around a US ZIP code, by a text in plain words ("honda civic 2020 touring", "red toyota suv under 20000"), by the site's filters, or both, with the site's sorts and pages of 24 cars. Cars.com turns the text into its own filters, given in read_from_query; when it reads no car in the text, the text is searched as a keyword, and a search with no match returns an empty list. Each car comes with its price in US dollars (with the fees its dealer disclosed), the amount of its last price drop, the MSRP of a new car, the site's deal rating (Great Deal, Good Deal, Fair Deal), mileage, pictures, specification, VIN, seller, the seller's rating and location. Some cars can be shipped: delivery and shipping_price then give the cost to the ZIP code of the search. The site strikes no price, so list_price is null, and the results show no coupon, stock line or review count: these fields are null. The first car can be a sponsored one, listed again further down. On the last pages, and when few cars match, the site adds cars beyond the radius. includeFilters returns the filters of the search with their values.

- Site: cars.com
- Address: `reduck/cars.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cars.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cars.com/search-products
```

## Input

- `page` (integer, optional): Page of 24 cars, up to page_count.
- `sort` (string, optional): Order of the results.
- `limit` (integer, optional): Most cars to return from the page.
- `query` (string, optional): What to look for, in plain words: make, model, year, trim, body style, color, price, such as honda civic 2020 touring or red toyota suv under 20000. A VIN works too. Omit to search by filters only.
- `endYear` (integer, optional): Newest model year.
- `filters` (array, optional): The site's other filters as key=value, one entry per value, taken from filters of a call with includeFilters: makes=honda, models=honda-civic, body_style_slugs=suv, deal_ratings=great, fuel_slugs=hybrid, seller_type=private_seller, one_owner=true, no_accidents=true, clean_title=true.
- `zipCode` (string, optional): US ZIP code of the shopper: distances and shipping prices are for it. Default: Chicago, 60606. A city named in query replaces it.
- `distance` (integer, optional): Radius in miles around the ZIP code; 9999 is nationwide. Default: the site's own.
- `maxPrice` (integer, optional): Highest price, in US dollars.
- `minPrice` (integer, optional): Lowest price, in US dollars.
- `condition` (string, optional): New, used or certified pre-owned cars. Default: all.
- `startYear` (integer, optional): Oldest model year.
- `maxMileage` (integer, optional): Highest mileage, in miles: one of the site's steps, such as 10000, 50000, 100000, 150000.
- `includeFilters` (boolean, optional): True also returns the filters of this search, with their keys and values. The models of a make come once the make is chosen.
- `includeShippable` (boolean, optional): False leaves out the cars from further away that can be shipped.

## Output

- `items` (array, required)
- `currency` (string, required)
- `total_results` (integer, required): The site stops counting at 10000.
- `url` (string, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `filters` (array, optional)
- `ships_to` (string | null, optional)
- `page_count` (integer, optional)
- `radius_miles` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `read_from_query` (array, optional)

## FAQ

### What does "Search cars on Cars.com" do?

Searches the new, used and certified cars for sale on cars.com around a US ZIP code, by a text in plain words ("honda civic 2020 touring", "red toyota suv under 20000"), by the site's filters, or both, with the site's sorts and pages of 24 cars. Cars.com turns the text into its own filters, given in read_from_query; when it reads no car in the text, the text is searched as a keyword, and a search with no match returns an empty list. Each car comes with its price in US dollars (with the fees its dealer disclosed), the amount of its last price drop, the MSRP of a new car, the site's deal rating (Great Deal, Good Deal, Fair Deal), mileage, pictures, specification, VIN, seller, the seller's rating and location. Some cars can be shipped: delivery and shipping_price then give the cost to the ZIP code of the search. The site strikes no price, so list_price is null, and the results show no coupon, stock line or review count: these fields are null. The first car can be a sponsored one, listed again further down. On the last pages, and when few cars match, the site adds cars beyond the radius. includeFilters returns the filters of the search with their values.

### How do I automatically search cars on Cars.com on cars.com?

Ask an AI agent connected to Reduck to run reduck/cars.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cars.com/search-products

### Is there a cars.com API to search cars on Cars.com?

You do not need one. "Search cars on Cars.com" drives the real cars.com pages in a browser, so it works whether or not cars.com offers an API for this.

### What information do I need to provide?

Optional: page, sort, limit, query, endYear, filters, zipCode, distance, maxPrice, minPrice, condition, startYear, maxMileage, includeFilters, includeShippable.

### What does it return?

It returns url, page, items, title, filters, currency, ships_to, page_count, radius_miles, has_next_page, total_results, read_from_query.

### Do I need to be logged in to cars.com?

No. It only uses pages of cars.com that are reachable without signing in.

### Does it change anything on cars.com, or only read data?

It only reads. It looks things up on cars.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cars.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cars.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cars.com/search-products
