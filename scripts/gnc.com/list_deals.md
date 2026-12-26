# List GNC deals

Automatically list GNC deals on gnc.com. List the products on the deals pages of GNC (gnc.com, United States), as its Deals menu gives them: bundles, last chance, buy one get one and more. Returns the products of one page in deals, each with its price, struck-through list_price, discount, promotions, picture, rating and badges, and the deals pages of the menu in tabs, with the id to pass back as tab. Without tab, it reads the bundles page, where most reduced prices are shown on the card. On the other pages, GNC mostly leaves the card's price as it is and writes the offer beside it: list_price is then null and promotions says it, for example "LAST CHANCE! 40% OFF APPLIED IN CART" or "BOGO 50% OFF! USE CODE: JUST4YOU". A product with no list_price and no promotion can appear too. Pass next_cursor back as cursor for the next page; it is null on the last one. Prices are in US dollars.

- Site: gnc.com
- Address: `reduck/gnc.com/list_deals`
- Updated: 2026-12-25 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gnc.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gnc.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example "deals-last-chance". Default: the bundles page.
- `cursor` (string, optional): next_cursor of the previous page. It holds the deals page too: tab is then not used.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (string | null, required)
- `total_products` (integer | null, required): The number of products GNC counts on all the pages of this deals page. Null when it gives none.

## FAQ

### What does "List GNC deals" do?

List the products on the deals pages of GNC (gnc.com, United States), as its Deals menu gives them: bundles, last chance, buy one get one and more. Returns the products of one page in deals, each with its price, struck-through list_price, discount, promotions, picture, rating and badges, and the deals pages of the menu in tabs, with the id to pass back as tab. Without tab, it reads the bundles page, where most reduced prices are shown on the card. On the other pages, GNC mostly leaves the card's price as it is and writes the offer beside it: list_price is then null and promotions says it, for example "LAST CHANCE! 40% OFF APPLIED IN CART" or "BOGO 50% OFF! USE CODE: JUST4YOU". A product with no list_price and no promotion can appear too. Pass next_cursor back as cursor for the next page; it is null on the last one. Prices are in US dollars.

### How do I automatically list GNC deals on gnc.com?

Ask an AI agent connected to Reduck to run reduck/gnc.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/list_deals

### Is there a gnc.com API to list GNC deals?

You do not need one. "List GNC deals" drives the real gnc.com pages in a browser, so it works whether or not gnc.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns url, tabs, deals, next_cursor, total_products.

### Do I need to be logged in to gnc.com?

No. It only uses pages of gnc.com that are reachable without signing in.

### Does it change anything on gnc.com, or only read data?

It only reads. It looks things up on gnc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gnc.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gnc.com/list_deals
