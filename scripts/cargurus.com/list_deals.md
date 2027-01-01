# List price drops on CarGurus US

Automatically list price drops on CarGurus US on cargurus.com. Lists the cars of cargurus.com whose price dropped recently, around a US ZIP code: the site's price drops filter, on used cars or on new cars, one page of about 22 at a time. CarGurus has no sale page. Each car comes with its price in US dollars, what its card says of dealer fees, the price before the drop and the amount, the price the site strikes through, deal rating, distance from market value, mileage, picture, specification, dealer and location. The site strikes the earlier price only on a car priced below its market value, so list_price can be null where price_before_drop is not. Pass one of the ids of tabs as tab to choose used or new cars.

- Site: cargurus.com
- Address: `reduck/cargurus.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.com/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs: price-drops (used cars) or new-car-price-drops.
- `page` (integer, optional): Page of results, up to page_count.
- `sort` (string, optional): Order of the results. best_deals exists for used cars only.
- `zipCode` (string, optional): US ZIP code to search around, such as 94103. Default: New York, 10001.
- `distance` (integer, optional): Radius in miles around the ZIP code: 10, 25, 50, 75, 100, 150, 200, 500, or 50000 for nationwide. Default: the site's own for that place.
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
- `total_results` (integer, optional)

## FAQ

### What does "List price drops on CarGurus US" do?

Lists the cars of cargurus.com whose price dropped recently, around a US ZIP code: the site's price drops filter, on used cars or on new cars, one page of about 22 at a time. CarGurus has no sale page. Each car comes with its price in US dollars, what its card says of dealer fees, the price before the drop and the amount, the price the site strikes through, deal rating, distance from market value, mileage, picture, specification, dealer and location. The site strikes the earlier price only on a car priced below its market value, so list_price can be null where price_before_drop is not. Pass one of the ids of tabs as tab to choose used or new cars.

### How do I automatically list price drops on CarGurus US on cargurus.com?

Ask an AI agent connected to Reduck to run reduck/cargurus.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.com/list_deals

### Is there a cargurus.com API to list price drops on CarGurus US?

You do not need one. "List price drops on CarGurus US" drives the real cargurus.com pages in a browser, so it works whether or not cargurus.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, zipCode, distance, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, ships_to, page_count, total_results.

### Do I need to be logged in to cargurus.com?

No. It only uses pages of cargurus.com that are reachable without signing in.

### Does it change anything on cargurus.com, or only read data?

It only reads. It looks things up on cargurus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.com/list_deals
