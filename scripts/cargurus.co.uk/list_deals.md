# List price drops on CarGurus UK

Automatically list price drops on CarGurus UK on cargurus.co.uk. Lists the used cars of cargurus.co.uk whose price dropped recently, the site's "recent price drops" filter, with each car's price, its price before the drop and the amount, deal rating, mileage, picture, location and dealer. Takes a postcode and radius, make or model ids, a sort and a page of 24. The places that list reduced cars come back in `tabs`.

- Site: cargurus.co.uk
- Address: `reduck/cargurus.co.uk/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cargurus.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/list_deals
```

## Input

- `tab` (string, optional): The id of a place from `tabs`. Only price-drops exists today.
- `zip` (string, optional): UK postcode to search around, such as SW1A 1AA. Without it, CarGurus picks the place.
- `page` (integer, optional): Page of 24 results, from 1.
- `distance` (integer, optional): Radius in miles around the postcode: 10, 25, 50, 75, 100, 150, 200, 500, or 50000 for nationwide.
- `sortType` (string, optional)
- `sortDirection` (string, optional)
- `makeModelTrimPaths` (array, optional): Make or model ids, such as m254 (Audi), as search-products returns them in `makes`.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `page_count` (integer, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List price drops on CarGurus UK" do?

Lists the used cars of cargurus.co.uk whose price dropped recently, the site's "recent price drops" filter, with each car's price, its price before the drop and the amount, deal rating, mileage, picture, location and dealer. Takes a postcode and radius, make or model ids, a sort and a page of 24. The places that list reduced cars come back in `tabs`.

### How do I automatically list price drops on CarGurus UK on cargurus.co.uk?

Ask an AI agent connected to Reduck to run reduck/cargurus.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/list_deals

### Is there a cargurus.co.uk API to list price drops on CarGurus UK?

You do not need one. "List price drops on CarGurus UK" drives the real cargurus.co.uk pages in a browser, so it works whether or not cargurus.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, zip, page, distance, sortType, sortDirection, makeModelTrimPaths.

### What does it return?

It returns tab, page, tabs, deals, currency, page_count, total_results.

### Do I need to be logged in to cargurus.co.uk?

No. It only uses pages of cargurus.co.uk that are reachable without signing in.

### Does it change anything on cargurus.co.uk, or only read data?

It only reads. It looks things up on cargurus.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cargurus.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cargurus.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cargurus.co.uk/list_deals
