# List very.co.uk deals

Automatically list very.co.uk deals on very.co.uk. The products very.co.uk (Very, UK) sells below their regular price now, one page at a time: by default its Sale; with tab, its Offers or its Black Friday deals (ids in tabs). Each deal gives id, url, name, brand, price and was price in GBP, saving and saving percent, when the price ends, the badge, images, options and variations, rating and review count. Takes the site's filters (brand, discount band, size, colour, category filters, price) as given in facets, its sort orders and paging. A place with no deal today returns an empty list. Stock and delivery are not in the site's listing data and come back null.

- Site: very.co.uk
- Address: `reduck/very.co.uk/list_deals`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/very.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/very.co.uk/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs: sale (the default), offers, black-friday-deals.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as an id from sort_options, e.g. price:ascending, price:descending, rating:descending, new_in:descending. Default: the site's relevance.
- `limit` (integer, optional): Deals per page.
- `price_max` (number, optional): Maximum price in GBP.
- `price_min` (number, optional): Minimum price in GBP.
- `refinements` (array, optional): Filters as filter:value, with the id and an option value of facets in an earlier answer, as written there (lower case), e.g. brand:bosch or discount:"50"-"70". Values of one filter are alternatives; different filters all apply.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `facets` (array, optional)
- `currency` (string, optional)
- `sort_options` (array, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List very.co.uk deals" do?

The products very.co.uk (Very, UK) sells below their regular price now, one page at a time: by default its Sale; with tab, its Offers or its Black Friday deals (ids in tabs). Each deal gives id, url, name, brand, price and was price in GBP, saving and saving percent, when the price ends, the badge, images, options and variations, rating and review count. Takes the site's filters (brand, discount band, size, colour, category filters, price) as given in facets, its sort orders and paging. A place with no deal today returns an empty list. Stock and delivery are not in the site's listing data and come back null.

### How do I automatically list very.co.uk deals on very.co.uk?

Ask an AI agent connected to Reduck to run reduck/very.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/very.co.uk/list_deals

### Is there a very.co.uk API to list very.co.uk deals?

You do not need one. "List very.co.uk deals" drives the real very.co.uk pages in a browser, so it works whether or not very.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns tab, page, tabs, deals, facets, currency, sort_options, has_next_page, total_results.

### Do I need to be logged in to very.co.uk?

No. It only uses pages of very.co.uk that are reachable without signing in.

### Does it change anything on very.co.uk, or only read data?

It only reads. It looks things up on very.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/very.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/very.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/very.co.uk/list_deals
