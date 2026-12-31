# List Canac deals

Automatically list Canac deals on canac.ca. List the products of Canac's deals page (Aubaines, canac.ca, hardware stores in Quebec, Canada), 48 at a time: each with its product code, URL, name, price in Canadian dollars with its unit, price before the discount, badge (special, flyer, clearance), picture and stock at the store. tabs gives the deals page and its departments, such as tools or bathroom: pass an id back as tab to read that one only. Takes Canac's sort, a price range and its filters, which filters returns. Pass next_cursor back as cursor for the next page; it is null on the last one. A few products show no price before the discount, or no price online: these fields are then null. zipCode sets the store that delivers to a Quebec postal code; without it, the store is the one Canac picks for the browser. A department with no deal today returns an empty list.

- Site: canac.ca
- Address: `reduck/canac.ca/list_deals`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canac.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canac.ca/list_deals
```

## Input

- `tab` (string, optional): A department of the deals page, by its id from tabs, for example AUB_OU. Without it: all the deals.
- `sort` (string, optional)
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `filters` (array, optional): Filters of the page, by their id from filters of an earlier run. Values of one filter are alternatives; different filters all apply.
- `zipCode` (string, optional): A Quebec postal code, for example G1V 2M2: prices and stock are those of the store that delivers to it.
- `language` (string, optional): The language of the site. The French site is the main one, and lists more deals.
- `maxPrice` (number, optional): In Canadian dollars.
- `minPrice` (number, optional): In Canadian dollars.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `store` (object, required): The store whose prices and stock are read.
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)
- `filters` (array, optional)

## FAQ

### What does "List Canac deals" do?

List the products of Canac's deals page (Aubaines, canac.ca, hardware stores in Quebec, Canada), 48 at a time: each with its product code, URL, name, price in Canadian dollars with its unit, price before the discount, badge (special, flyer, clearance), picture and stock at the store. tabs gives the deals page and its departments, such as tools or bathroom: pass an id back as tab to read that one only. Takes Canac's sort, a price range and its filters, which filters returns. Pass next_cursor back as cursor for the next page; it is null on the last one. A few products show no price before the discount, or no price online: these fields are then null. zipCode sets the store that delivers to a Quebec postal code; without it, the store is the one Canac picks for the browser. A department with no deal today returns an empty list.

### How do I automatically list Canac deals on canac.ca?

Ask an AI agent connected to Reduck to run reduck/canac.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canac.ca/list_deals

### Is there a canac.ca API to list Canac deals?

You do not need one. "List Canac deals" drives the real canac.ca pages in a browser, so it works whether or not canac.ca offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters, zipCode, language, maxPrice, minPrice.

### What does it return?

It returns tab, url, tabs, deals, store, filters, next_cursor, total_results.

### Do I need to be logged in to canac.ca?

No. It only uses pages of canac.ca that are reachable without signing in.

### Does it change anything on canac.ca, or only read data?

It only reads. It looks things up on canac.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canac.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canac.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canac.ca/list_deals
