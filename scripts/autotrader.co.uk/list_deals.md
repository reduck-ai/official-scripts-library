# List Autotrader UK new car deals

Automatically list Autotrader UK new car deals on autotrader.co.uk. List the brand new cars that Autotrader UK sells below the manufacturer's RRP: the full list behind "Brand new car deals" on its deals page, one page of about 25 at a time, around a UK postcode, optionally for one make and model and with the site's sort orders. Each deal gives its advert id (for get-product), name, price and RRP in pounds, the saving, pictures, stock line, location and dealer rating. Autotrader mixes a few lease offers into this list: they show a monthly price and no cash price, so their price is null. Returns tabs (the deals sections of the site), total_results and has_next_page. When Autotrader refuses this browser, the run fails with cause "blocked": run it again on another browser, from the United Kingdom.

- Site: autotrader.co.uk
- Address: `reduck/autotrader.co.uk/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autotrader.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/list_deals
```

## Input

- `tab` (string, optional): The deals section to read, by its id from tabs. new-car-deals: brand new cars below their RRP.
- `make` (string, optional): Make as Autotrader names it, e.g. "Volkswagen".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (default), price_asc, price_desc, distance, most_recent.
- `model` (string, optional): Model as Autotrader names it, e.g. "Golf". Needs make.
- `postcode` (string, optional): UK postcode that distances are measured from.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): GBP: every price is in pounds.
- `has_next_page` (boolean, required)
- `page_count` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Autotrader UK new car deals" do?

List the brand new cars that Autotrader UK sells below the manufacturer's RRP: the full list behind "Brand new car deals" on its deals page, one page of about 25 at a time, around a UK postcode, optionally for one make and model and with the site's sort orders. Each deal gives its advert id (for get-product), name, price and RRP in pounds, the saving, pictures, stock line, location and dealer rating. Autotrader mixes a few lease offers into this list: they show a monthly price and no cash price, so their price is null. Returns tabs (the deals sections of the site), total_results and has_next_page. When Autotrader refuses this browser, the run fails with cause "blocked": run it again on another browser, from the United Kingdom.

### How do I automatically list Autotrader UK new car deals on autotrader.co.uk?

Ask an AI agent connected to Reduck to run reduck/autotrader.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/list_deals

### Is there a autotrader.co.uk API to list Autotrader UK new car deals?

You do not need one. "List Autotrader UK new car deals" drives the real autotrader.co.uk pages in a browser, so it works whether or not autotrader.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, make, page, sort, model, postcode.

### What does it return?

It returns tab, url, page, tabs, deals, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to autotrader.co.uk?

No. It only uses pages of autotrader.co.uk that are reachable without signing in.

### Does it change anything on autotrader.co.uk, or only read data?

It only reads. It looks things up on autotrader.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autotrader.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autotrader.co.uk/list_deals
