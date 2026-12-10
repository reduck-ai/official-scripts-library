# List DHgate flash deals

Automatically list DHgate flash deals on dhgate.com. List the deals on DHgate's Flash Deals page, 60 at a time: each product's item code, name, URL, image, deal price and price before the deal (numbers and DHgate's labels), discount, currency, rating, units sold text, minimum order, free shipping and local warehouse flags, and the coupon it shows. By default it reads the page's All tab; pass tab (an id from tabs, e.g. a category) to read another, and next_cursor back as cursor for the next page (null after the last). Returns the page's tabs, which change with DHgate's events. Prices follow the store's currency for the browser (USD in the US).

- Site: dhgate.com
- Address: `reduck/dhgate.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dhgate.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dhgate.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the Flash Deals page, by its id from tabs ("one" is All). Omit for All.
- `cursor` (integer, optional): next_cursor of the previous call; 1 for the first page.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string, optional)

## FAQ

### What does "List DHgate flash deals" do?

List the deals on DHgate's Flash Deals page, 60 at a time: each product's item code, name, URL, image, deal price and price before the deal (numbers and DHgate's labels), discount, currency, rating, units sold text, minimum order, free shipping and local warehouse flags, and the coupon it shows. By default it reads the page's All tab; pass tab (an id from tabs, e.g. a category) to read another, and next_cursor back as cursor for the next page (null after the last). Returns the page's tabs, which change with DHgate's events. Prices follow the store's currency for the browser (USD in the US).

### How do I automatically list DHgate flash deals on dhgate.com?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/list_deals

### Is there a dhgate.com API to list DHgate flash deals?

You do not need one. "List DHgate flash deals" drives the real dhgate.com pages in a browser, so it works whether or not dhgate.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor.

### Do I need to be logged in to dhgate.com?

No. It only uses pages of dhgate.com that are reachable without signing in.

### Does it change anything on dhgate.com, or only read data?

It only reads. It looks things up on dhgate.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dhgate.com/list_deals
