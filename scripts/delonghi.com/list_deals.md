# List De'Longhi Germany deals

Automatically list De'Longhi Germany deals on delonghi.com. List the products of the offers page (Angebote) of De'Longhi's German store (delonghi.com/de-de), 9 a page: each product's name, link, model id, deal price in euros and the crossed-out price before the discount, the lowest price of the last 30 days, promotions, picture and Feefo rating when Feefo answers. Returns the offers pages found in the store's menu as tabs: pass a tab's id to read that page. Optional sort and filters (discount, price range, colour, series, category) by the ids each answer returns. A product of an offers page without a reduced price has a null price before discount. When no offer runs, deals is empty.

- Site: delonghi.com
- Address: `reduck/delonghi.com/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/delonghi.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/delonghi.com/list_deals
```

## Input

- `tab` (string, optional): An offers page by its id from tabs (for example angebote/0-finanzierung). Omit for the main offers page.
- `page` (integer, optional): The page, 9 products each; next_page of the previous answer.
- `sort` (string, optional): A sort by its id from sorting_options. Omit for the page's default order.
- `refine` (array, optional): Filters as id=value, each taken from refinements[].options[].value of an earlier answer.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `sort` (string | null, optional)
- `currency` (string, optional)
- `next_page` (integer | null, optional)
- `refinements` (array, optional)
- `sorting_options` (array, optional)

## FAQ

### What does "List De'Longhi Germany deals" do?

List the products of the offers page (Angebote) of De'Longhi's German store (delonghi.com/de-de), 9 a page: each product's name, link, model id, deal price in euros and the crossed-out price before the discount, the lowest price of the last 30 days, promotions, picture and Feefo rating when Feefo answers. Returns the offers pages found in the store's menu as tabs: pass a tab's id to read that page. Optional sort and filters (discount, price range, colour, series, category) by the ids each answer returns. A product of an offers page without a reduced price has a null price before discount. When no offer runs, deals is empty.

### How do I automatically list De'Longhi Germany deals on delonghi.com?

Ask an AI agent connected to Reduck to run reduck/delonghi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delonghi.com/list_deals

### Is there a delonghi.com API to list De'Longhi Germany deals?

You do not need one. "List De'Longhi Germany deals" drives the real delonghi.com pages in a browser, so it works whether or not delonghi.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, refine.

### What does it return?

It returns tab, url, page, sort, tabs, deals, total, currency, next_page, refinements, sorting_options.

### Do I need to be logged in to delonghi.com?

No. It only uses pages of delonghi.com that are reachable without signing in.

### Does it change anything on delonghi.com, or only read data?

It only reads. It looks things up on delonghi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/delonghi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delonghi.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/delonghi.com/list_deals
