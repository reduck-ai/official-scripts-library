# Search Autotrader (US) cars

Automatically search Autotrader (US) cars on autotrader.com. Search the new, used and certified cars for sale on Autotrader.com (United States), by free text ("2020 toyota camry"), make and model, price, year, mileage and the site's other filters, around a US ZIP code, with the site's sort orders. Returns one page of 25 cars with their listing id, name, price in US dollars (dealer fees included when dealer_fees says so), the MSRP of a new car or the previous asking price of a reduced one, price history, Autotrader's price rating, picture, mileage, VIN, specification, and the seller with its rating, phone and distance, plus the total count and has_next_page. rating and review_count are the dealer's. A search with no match returns an empty list. An unknown ZIP code fails with cause "invalid_zip", a filter value the site does not know with cause "invalid_filter". The cars of the "Picked for You" band, which are advice beside the results, are left out.

- Site: autotrader.com
- Address: `reduck/autotrader.com/search-products`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autotrader.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autotrader.com/search-products
```

## Input

- `make` (string, optional): Autotrader's code of a make, in capitals: "HONDA", "TOYOTA", "FORD", "BMW". When you do not know it, use query.
- `page` (integer, optional): Result page, 25 cars each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance, derivedpriceASC (lowest price), derivedpriceDESC, distanceASC (closest), datelistedDESC (newest listing), datelistedASC, mileageASC (lowest), mileageDESC, yearDESC (newest car), yearASC.
- `model` (string, optional): Autotrader's code of a model, in capitals: "CIVIC", "CAMRY". Needs make. When you do not know it, use query.
- `query` (string, optional): Free text, e.g. "honda civic hybrid", "2020 toyota camry". Autotrader also looks in the sellers' descriptions, so some other cars can appear: for one model only, use make and model.
- `radius` (integer, optional): Distance from the ZIP code in miles, 0 for the whole country. Autotrader's own default is 25.
- `zipCode` (string, optional): US ZIP code of the shopper, e.g. "60601": results and distances are around it. Without it, 10001 (New York).
- `max_year` (integer, optional): Newest model year.
- `min_year` (integer, optional): Oldest model year.
- `fuel_type` (array, optional): Fuel types by Autotrader's code: GSL (gasoline), DSL (diesel), HYB (hybrid), ELE (electric), HYD (hydrogen).
- `max_price` (integer, optional): Maximum price in US dollars.
- `min_price` (integer, optional): Minimum price in US dollars.
- `body_style` (array, optional): Body styles by Autotrader's code: CONVERT, COUPE, HATCH, SEDAN, SUVCROSS, TRUCKS, VANMV, WAGON.
- `drive_type` (array, optional): Drive types.
- `max_mileage` (integer, optional): Maximum mileage in miles.
- `min_mileage` (integer, optional): Minimum mileage in miles.
- `seller_type` (string, optional): d: dealers only, p: private sellers only.
- `listing_type` (string, optional): Which cars to search.
- `price_rating` (array, optional): Only cars that Autotrader rates a good or a great price.
- `transmission` (string, optional): AUT (automatic) or MAN (manual).
- `exterior_color` (array, optional): Exterior colors in capitals: BLACK, WHITE, BLUE, RED, GRAY, SILVER...

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `currency` (string, required)
- `ships_to` (string | null, required): The ZIP code the page searches around.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `heading` (string | null, optional): The title of the results, as the page writes it.

## FAQ

### What does "Search Autotrader (US) cars" do?

Search the new, used and certified cars for sale on Autotrader.com (United States), by free text ("2020 toyota camry"), make and model, price, year, mileage and the site's other filters, around a US ZIP code, with the site's sort orders. Returns one page of 25 cars with their listing id, name, price in US dollars (dealer fees included when dealer_fees says so), the MSRP of a new car or the previous asking price of a reduced one, price history, Autotrader's price rating, picture, mileage, VIN, specification, and the seller with its rating, phone and distance, plus the total count and has_next_page. rating and review_count are the dealer's. A search with no match returns an empty list. An unknown ZIP code fails with cause "invalid_zip", a filter value the site does not know with cause "invalid_filter". The cars of the "Picked for You" band, which are advice beside the results, are left out.

### How do I automatically search Autotrader (US) cars on autotrader.com?

Ask an AI agent connected to Reduck to run reduck/autotrader.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.com/search-products

### Is there a autotrader.com API to search Autotrader (US) cars?

You do not need one. "Search Autotrader (US) cars" drives the real autotrader.com pages in a browser, so it works whether or not autotrader.com offers an API for this.

### What information do I need to provide?

Optional: make, page, sort, model, query, radius, zipCode, max_year, min_year, fuel_type, max_price, min_price, body_style, drive_type, max_mileage, min_mileage, seller_type, listing_type, price_rating, transmission, exterior_color.

### What does it return?

It returns url, page, items, heading, currency, ships_to, has_next_page, total_results.

### Do I need to be logged in to autotrader.com?

No. It only uses pages of autotrader.com that are reachable without signing in.

### Does it change anything on autotrader.com, or only read data?

It only reads. It looks things up on autotrader.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autotrader.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autotrader.com/search-products
