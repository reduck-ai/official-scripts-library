# List Halfords deals

Automatically list Halfords deals on halfords.com. List the products on Halfords' (halfords.com, UK) deals pages, one page of 24 at a time: by default its list of all deals, or one of its other deals and clearance pages (motoring, cycling, workshop, technology…) by the id from tabs. Each product has its id, name, link, price and price before the discount in pounds sterling, the saving as the page writes it, offer texts, badges, rating, review count and picture. The site also puts products there whose only deal is an offer text (a multibuy, a member offer): their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last one. The tiles show no stock and no delivery: Get Halfords product gives them.

- Site: halfords.com
- Address: `reduck/halfords.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/halfords.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/halfords.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example great-offers/cycling-deals-and-offers). Default: all deals.
- `sort` (string, optional): Sort order of the page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals and clearance pages of the site's menu.
- `deals` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Halfords deals" do?

List the products on Halfords' (halfords.com, UK) deals pages, one page of 24 at a time: by default its list of all deals, or one of its other deals and clearance pages (motoring, cycling, workshop, technology…) by the id from tabs. Each product has its id, name, link, price and price before the discount in pounds sterling, the saving as the page writes it, offer texts, badges, rating, review count and picture. The site also puts products there whose only deal is an offer text (a multibuy, a member offer): their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last one. The tiles show no stock and no delivery: Get Halfords product gives them.

### How do I automatically list Halfords deals on halfords.com?

Ask an AI agent connected to Reduck to run reduck/halfords.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/halfords.com/list_deals

### Is there a halfords.com API to list Halfords deals?

You do not need one. "List Halfords deals" drives the real halfords.com pages in a browser, so it works whether or not halfords.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, next_cursor, total_results.

### Do I need to be logged in to halfords.com?

No. It only uses pages of halfords.com that are reachable without signing in.

### Does it change anything on halfords.com, or only read data?

It only reads. It looks things up on halfords.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/halfords.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/halfords.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/halfords.com/list_deals
