# List GameLoot deals

Automatically list GameLoot deals on gameloot.in. List the products GameLoot (gameloot.in) sells below their regular price, from its shop with the On sale filter, 12 per page: each product's URL, id, name, sale price and price before the discount in INR, picture, stock line, condition and card labels. Optional: the site's sort and the page number. Returns the deals places it reads (tabs) and the total count the page states.

- Site: gameloot.in
- Address: `reduck/gameloot.in/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gameloot.in/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gameloot.in/list_deals
```

## Input

- `tab` (string, optional): The deals place, by its id from tabs. Only on-sale: the shop's On sale filter.
- `page` (integer, optional): The page, 12 deals per page.
- `sort` (string, optional): The site's sort: default, popularity, rating, date (latest), price (low to high), price-desc (high to low).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List GameLoot deals" do?

List the products GameLoot (gameloot.in) sells below their regular price, from its shop with the On sale filter, 12 per page: each product's URL, id, name, sale price and price before the discount in INR, picture, stock line, condition and card labels. Optional: the site's sort and the page number. Returns the deals places it reads (tabs) and the total count the page states.

### How do I automatically list GameLoot deals on gameloot.in?

Ask an AI agent connected to Reduck to run reduck/gameloot.in/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameloot.in/list_deals

### Is there a gameloot.in API to list GameLoot deals?

You do not need one. "List GameLoot deals" drives the real gameloot.in pages in a browser, so it works whether or not gameloot.in offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to gameloot.in?

No. It only uses pages of gameloot.in that are reachable without signing in.

### Does it change anything on gameloot.in, or only read data?

It only reads. It looks things up on gameloot.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gameloot.in/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameloot.in/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gameloot.in/list_deals
