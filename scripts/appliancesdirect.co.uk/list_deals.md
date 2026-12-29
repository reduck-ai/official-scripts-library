# List Appliances Direct deals

Automatically list Appliances Direct deals on appliancesdirect.co.uk. List the products of a deals page of appliancesdirect.co.uk (UK), 24 at a time: url, name, brand, price in pounds, list_price and saving, coupon (the code, trade-in, cashback or pair that takes more off price, with its conditions), images, availability, rating, condition, delivery, badges and features. tabs gives the deals pages the site has now (cooking, laundry, TVs, one for each brand on sale and more); pass the id of one as tab, else the first is read. Optional: a sort order (saving puts the highest amount first) and a price range. The site can put a product with no reduction on a deals page: its saving and list_price are then null. For some reduced products the site gives the saving alone, and list_price is null. The deals pages change with the sales of the shop, and a tab it no longer has is refused with the list of those it has.

- Site: appliancesdirect.co.uk
- Address: `reduck/appliancesdirect.co.uk/list_deals`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/appliancesdirect.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example /d/laundry-deals. Omit for the first one.
- `page` (integer, optional): Page of 24 products. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Omit for the site's own, popularity.
- `price_max` (integer, optional): Highest price, in pounds.
- `price_min` (integer, optional): Lowest price, in pounds.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `heading` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Appliances Direct deals" do?

List the products of a deals page of appliancesdirect.co.uk (UK), 24 at a time: url, name, brand, price in pounds, list_price and saving, coupon (the code, trade-in, cashback or pair that takes more off price, with its conditions), images, availability, rating, condition, delivery, badges and features. tabs gives the deals pages the site has now (cooking, laundry, TVs, one for each brand on sale and more); pass the id of one as tab, else the first is read. Optional: a sort order (saving puts the highest amount first) and a price range. The site can put a product with no reduction on a deals page: its saving and list_price are then null. For some reduced products the site gives the saving alone, and list_price is null. The deals pages change with the sales of the shop, and a tab it no longer has is refused with the list of those it has.

### How do I automatically list Appliances Direct deals on appliancesdirect.co.uk?

Ask an AI agent connected to Reduck to run reduck/appliancesdirect.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/list_deals

### Is there a appliancesdirect.co.uk API to list Appliances Direct deals?

You do not need one. "List Appliances Direct deals" drives the real appliancesdirect.co.uk pages in a browser, so it works whether or not appliancesdirect.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, heading, has_next_page, total_results.

### Do I need to be logged in to appliancesdirect.co.uk?

No. It only uses pages of appliancesdirect.co.uk that are reachable without signing in.

### Does it change anything on appliancesdirect.co.uk, or only read data?

It only reads. It looks things up on appliancesdirect.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/appliancesdirect.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/appliancesdirect.co.uk/list_deals
