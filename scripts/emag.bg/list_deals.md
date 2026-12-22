# List emag.bg deals

Automatically list emag.bg deals on emag.bg. List the products of emag.bg's deals ("Офертите на eMAG"): the campaign pages that page links to (for example Xmas Deals or Electro Weekend) in tabs, each with its id, and the products of one campaign in deals, with price in euro, the earlier or recommended retail price (ПЦД) the card shows, discount badge, badges, rating, stock line and picture. Without tab, it reads the first campaign that lists products; pass a tab id from tabs to read another, and page for the next pages. A campaign split in category tiles returns no deals and adds its tiles to tabs. Campaigns change with each sale: take tab ids from a recent run.

- Site: emag.bg
- Address: `reduck/emag.bg/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/emag.bg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/emag.bg/list_deals
```

## Input

- `tab` (string, optional): The id of a deals campaign, from tabs of an earlier run, for example label-campaign/xmas-deals-08-12-2026-11-01-2027. Default: the first campaign of the deals page.
- `page` (integer, optional): Result page of the campaign, 1 for the first. About 60 products per page.

## Output

- `tab` (string, required)
- `url` (string, required): The page read, after the site's redirects.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `title` (string | null, optional): The heading of the listing, as the page writes it.

## FAQ

### What does "List emag.bg deals" do?

List the products of emag.bg's deals ("Офертите на eMAG"): the campaign pages that page links to (for example Xmas Deals or Electro Weekend) in tabs, each with its id, and the products of one campaign in deals, with price in euro, the earlier or recommended retail price (ПЦД) the card shows, discount badge, badges, rating, stock line and picture. Without tab, it reads the first campaign that lists products; pass a tab id from tabs to read another, and page for the next pages. A campaign split in category tiles returns no deals and adds its tiles to tabs. Campaigns change with each sale: take tab ids from a recent run.

### How do I automatically list emag.bg deals on emag.bg?

Ask an AI agent connected to Reduck to run reduck/emag.bg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.bg/list_deals

### Is there a emag.bg API to list emag.bg deals?

You do not need one. "List emag.bg deals" drives the real emag.bg pages in a browser, so it works whether or not emag.bg offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to emag.bg?

No. It only uses pages of emag.bg that are reachable without signing in.

### Does it change anything on emag.bg, or only read data?

It only reads. It looks things up on emag.bg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/emag.bg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.bg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/emag.bg/list_deals
