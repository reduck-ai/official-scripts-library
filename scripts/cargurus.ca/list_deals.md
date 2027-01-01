# List price drops on CarGurus Canada

Automatically list price drops on CarGurus Canada on cargurus.ca. Lists the cars of cargurus.ca whose price dropped recently, around a Canadian postal code: the site's "Only show recent price drops" filter, on used cars or on new cars, 24 at a time. CarGurus has no sale page. Each car comes with its price in Canadian dollars, the price before the drop and the amount, the price the site strikes through, deal rating, distance from market value, mileage, picture, specification, dealer and location. The site strikes the earlier price only on a car priced below its market value, so list_price can be null where price_before_drop is not. Pass one of the ids of tabs as tab to choose used or new cars.

- Site: cargurus.ca
- Address: `reduck/cargurus.ca/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs: price-drops (used cars) or new-car-price-drops.
- `lang` (string, optional): Language of the site.
- `page` (integer, optional): Page of 24 cars, up to page_count.
- `sort` (string, optional): Order of the results. best_match and best_deals exist for used cars only.
- `zipCode` (string, optional): Full Canadian postal code to search around, such as H2X 1Y4. Default: Toronto, M5V 2T6.
- `distance` (integer, optional): Radius in kilometres around the postal code: 25, 50, 75, 100, 250, 500, or 50000 for nationwide. Default: the site's own for that place.
- `maxPrice` (integer, optional): Highest price, in Canadian dollars.
- `minPrice` (integer, optional): Lowest price, in Canadian dollars.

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

### What does "List price drops on CarGurus Canada" do?

Lists the cars of cargurus.ca whose price dropped recently, around a Canadian postal code: the site's "Only show recent price drops" filter, on used cars or on new cars, 24 at a time. CarGurus has no sale page. Each car comes with its price in Canadian dollars, the price before the drop and the amount, the price the site strikes through, deal rating, distance from market value, mileage, picture, specification, dealer and location. The site strikes the earlier price only on a car priced below its market value, so list_price can be null where price_before_drop is not. Pass one of the ids of tabs as tab to choose used or new cars.

### How do I automatically list price drops on CarGurus Canada on cargurus.ca?

Ask an AI agent connected to Reduck to run reduck/cargurus.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/list_deals

### Is there a cargurus.ca API to list price drops on CarGurus Canada?

You do not need one. "List price drops on CarGurus Canada" drives the real cargurus.ca pages in a browser, so it works whether or not cargurus.ca offers an API for this.

### What information do I need to provide?

Optional: tab, lang, page, sort, zipCode, distance, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, ships_to, page_count, total_results.

### Do I need to be logged in to cargurus.ca?

No. It only uses pages of cargurus.ca that are reachable without signing in.

### Does it change anything on cargurus.ca, or only read data?

It only reads. It looks things up on cargurus.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.ca/list_deals
