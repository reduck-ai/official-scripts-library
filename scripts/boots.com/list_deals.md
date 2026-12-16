# List Boots deals

Automatically list Boots deals on boots.com. List the products on a Boots (boots.com, UK) offers page, and the offers pages Boots links from its Offers hub. Without tab, reads Boots' fragrance offers; pass tab, the id of one of the returned tabs (for example "toiletries/toiletries-offers"), to read another. Returns the first page of that listing as Boots loads it (up to 48 products) with its total count, and for each product its URL, name, brand, price in GBP, the struck-through price and its label ("Was" or "Worth") with the saving when it is reduced, the promotion texts of the card (multibuys, codes), rating, review count, picture and stock. A product on the page with a promotion but no price cut has list_price null. A tab that is a campaign page with no product list is refused with an error. Boots refuses many browsers outside the UK: run it on a cloud browser with a UK address (browser: "cloud", country: "GB").

- Site: boots.com
- Address: `reduck/boots.com/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.com/list_deals
```

## Input

- `tab` (string, optional): The id of an offers page, from tabs (its path on boots.com, e.g. "toiletries/toiletries-offers"). Default: fragrance/fragrance-offers.
- `sort` (string, optional)

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The offers pages Boots' Offers hub links to. Pass id back as tab.
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)

## FAQ

### What does "List Boots deals" do?

List the products on a Boots (boots.com, UK) offers page, and the offers pages Boots links from its Offers hub. Without tab, reads Boots' fragrance offers; pass tab, the id of one of the returned tabs (for example "toiletries/toiletries-offers"), to read another. Returns the first page of that listing as Boots loads it (up to 48 products) with its total count, and for each product its URL, name, brand, price in GBP, the struck-through price and its label ("Was" or "Worth") with the saving when it is reduced, the promotion texts of the card (multibuys, codes), rating, review count, picture and stock. A product on the page with a promotion but no price cut has list_price null. A tab that is a campaign page with no product list is refused with an error. Boots refuses many browsers outside the UK: run it on a cloud browser with a UK address (browser: "cloud", country: "GB").

### How do I automatically list Boots deals on boots.com?

Ask an AI agent connected to Reduck to run reduck/boots.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/list_deals

### Is there a boots.com API to list Boots deals?

You do not need one. "List Boots deals" drives the real boots.com pages in a browser, so it works whether or not boots.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort.

### What does it return?

It returns tab, url, tabs, deals, total, currency.

### Do I need to be logged in to boots.com?

No. It only uses pages of boots.com that are reachable without signing in.

### Does it change anything on boots.com, or only read data?

It only reads. It looks things up on boots.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.com/list_deals
