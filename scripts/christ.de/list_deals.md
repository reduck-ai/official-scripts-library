# List CHRIST deals

Automatically list CHRIST deals on christ.de. List the products on sale at the German jeweller CHRIST (christ.de), up to 60 a page: id, url, name, brand, price in euros, price before the discount, badges, picture and rating. Reads the whole sale, or one of the deals pages of the shop's Sale menu (women's jewellery, men's watches, second-chance items and more) by its id from tabs. Takes the shop's sort (highest discount first, for example), price range, "Online verfügbar" switch and filters, and returns the filters the page offers. A few products of the sale show no price before the discount: their list_price is null. deals is empty when nothing matches.

- Site: christ.de
- Address: `reduck/christ.de/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/christ.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/christ.de/list_deals
```

## Input

- `tab` (string, optional): A deals page of the Sale menu, by its id from tabs. Omit for the whole sale.
- `page` (integer, optional): Page of the list, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Relevancy-desc (Beliebteste, the shop's default), Neu-desc (newest), Price-asc, Price-desc, AverageRating-desc (best rated), ProzentualerRabatt-desc (highest discount in percent).
- `limit` (integer, optional): How many products of the page to return, from its top.
- `filters` (array, optional): Filters of the shop as group:option, taken from filters of an earlier call with the same tab, for example Marke:Fossil. Options of one group are alternatives; different groups all apply. One the page does not offer is refused.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.
- `available_online` (boolean, optional): True keeps only the products that can be ordered online now (the shop's switch Online verfügbar).

## Output

- `tab` (string | null, required): The id of the deals page read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages of the shop's Sale menu now.
- `deals` (array, required)
- `filters` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List CHRIST deals" do?

List the products on sale at the German jeweller CHRIST (christ.de), up to 60 a page: id, url, name, brand, price in euros, price before the discount, badges, picture and rating. Reads the whole sale, or one of the deals pages of the shop's Sale menu (women's jewellery, men's watches, second-chance items and more) by its id from tabs. Takes the shop's sort (highest discount first, for example), price range, "Online verfügbar" switch and filters, and returns the filters the page offers. A few products of the sale show no price before the discount: their list_price is null. deals is empty when nothing matches.

### How do I automatically list CHRIST deals on christ.de?

Ask an AI agent connected to Reduck to run reduck/christ.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/christ.de/list_deals

### Is there a christ.de API to list CHRIST deals?

You do not need one. "List CHRIST deals" drives the real christ.de pages in a browser, so it works whether or not christ.de offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters, price_max, price_min, available_online.

### What does it return?

It returns tab, url, page, tabs, deals, filters, has_next_page, total_results.

### Do I need to be logged in to christ.de?

No. It only uses pages of christ.de that are reachable without signing in.

### Does it change anything on christ.de, or only read data?

It only reads. It looks things up on christ.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/christ.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/christ.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/christ.de/list_deals
