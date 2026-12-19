# List Bunnings Australia deals

Automatically list Bunnings Australia deals on bunnings.com.au. List the products bunnings.com.au marks with an offer, across the whole range, 36 a page. By default the products of its "New Lowest Prices" offer: those whose price Bunnings has lowered. Pass tab to read another offer the site lists (for example "Redemption Offer", a bonus from the brand on purchase), by its id from tabs. Returns tab, url, page, total_count, has_next_page, currency (AUD), tabs (each offer the site lists, with its product count) and deals: item_number (which Get Bunnings product takes), url, name, brand, price, list_price, images, rating, review_count, offers and fulfilment. Bunnings shows no price before a reduction, so list_price is null. An offer with no product today returns an empty list. When Bunnings refuses this browser, the run fails with cause "blocked": run it again from another browser in Australia.

- Site: bunnings.com.au
- Address: `reduck/bunnings.com.au/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bunnings.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/list_deals
```

## Input

- `tab` (string, optional): The offer to list, by its id from tabs. Default: New Lowest Prices, the products whose price Bunnings lowered.
- `page` (integer, optional): Result page, 36 products a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Bunnings Australia deals" do?

List the products bunnings.com.au marks with an offer, across the whole range, 36 a page. By default the products of its "New Lowest Prices" offer: those whose price Bunnings has lowered. Pass tab to read another offer the site lists (for example "Redemption Offer", a bonus from the brand on purchase), by its id from tabs. Returns tab, url, page, total_count, has_next_page, currency (AUD), tabs (each offer the site lists, with its product count) and deals: item_number (which Get Bunnings product takes), url, name, brand, price, list_price, images, rating, review_count, offers and fulfilment. Bunnings shows no price before a reduction, so list_price is null. An offer with no product today returns an empty list. When Bunnings refuses this browser, the run fails with cause "blocked": run it again from another browser in Australia.

### How do I automatically list Bunnings Australia deals on bunnings.com.au?

Ask an AI agent connected to Reduck to run reduck/bunnings.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/list_deals

### Is there a bunnings.com.au API to list Bunnings Australia deals?

You do not need one. "List Bunnings Australia deals" drives the real bunnings.com.au pages in a browser, so it works whether or not bunnings.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_count, has_next_page.

### Do I need to be logged in to bunnings.com.au?

No. It only uses pages of bunnings.com.au that are reachable without signing in.

### Does it change anything on bunnings.com.au, or only read data?

It only reads. It looks things up on bunnings.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bunnings.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bunnings.com.au/list_deals
