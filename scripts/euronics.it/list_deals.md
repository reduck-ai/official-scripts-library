# List Euronics Italy deals

Automatically list Euronics Italy deals on euronics.it. List the products of a euronics.it deals page, 48 a page: by default the sale the site's top banner promotes (for example Sottocosto), else its Outlet. Each product has its id, name, link, price and currency, crossed-out previous price, recommended price, discount badge, badges, picture and online availability. Returns tabs: the deals pages the site links to now (its banner sales and Outlet), each with an id to pass back as tab. A deals page with no product returns an empty list.

- Site: euronics.it
- Address: `reduck/euronics.it/list_deals`
- Updated: 2026-12-21 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euronics.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euronics.it/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs (for example outlet). Leave out for the sale of the site's banner.
- `page` (integer, optional)

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer | null, optional)
- `currency` (string, optional)

## FAQ

### What does "List Euronics Italy deals" do?

List the products of a euronics.it deals page, 48 a page: by default the sale the site's top banner promotes (for example Sottocosto), else its Outlet. Each product has its id, name, link, price and currency, crossed-out previous price, recommended price, discount badge, badges, picture and online availability. Returns tabs: the deals pages the site links to now (its banner sales and Outlet), each with an id to pass back as tab. A deals page with no product returns an empty list.

### How do I automatically list Euronics Italy deals on euronics.it?

Ask an AI agent connected to Reduck to run reduck/euronics.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.it/list_deals

### Is there a euronics.it API to list Euronics Italy deals?

You do not need one. "List Euronics Italy deals" drives the real euronics.it pages in a browser, so it works whether or not euronics.it offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to euronics.it?

No. It only uses pages of euronics.it that are reachable without signing in.

### Does it change anything on euronics.it, or only read data?

It only reads. It looks things up on euronics.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euronics.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euronics.it/list_deals
