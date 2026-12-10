# List Boost Mobile phone deals

Automatically list Boost Mobile phone deals on boostmobile.com. List the phones of a Boost Mobile deals filter in its phone shop, 12 a page: each phone's name, brand, product URL, picture, the deal price, the price before the deal when the card strikes one, and the card's badges (for example Store-to-Door). Without a tab, it reads Top Deals; the other deals filters of the shop are free-phones, pay-with-affirm, newly-released and renewed (tabs gives the one read, as the shop hides the other filters once one applies). Returns the total count and has_next_page; pass page for the next page. A deal price can require a plan and a number brought to Boost: the product page gives the terms.

- Site: boostmobile.com
- Address: `reduck/boostmobile.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boostmobile.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/list_deals
```

## Input

- `tab` (string, optional): A deals filter, by its id from tabs (top-deals, free-phones, pay-with-affirm, newly-released, renewed).
- `page` (integer, optional): Result page, 12 phones a page. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals filters the shop offers.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional): How many phones the filter holds, over all pages.

## FAQ

### What does "List Boost Mobile phone deals" do?

List the phones of a Boost Mobile deals filter in its phone shop, 12 a page: each phone's name, brand, product URL, picture, the deal price, the price before the deal when the card strikes one, and the card's badges (for example Store-to-Door). Without a tab, it reads Top Deals; the other deals filters of the shop are free-phones, pay-with-affirm, newly-released and renewed (tabs gives the one read, as the shop hides the other filters once one applies). Returns the total count and has_next_page; pass page for the next page. A deal price can require a plan and a number brought to Boost: the product page gives the terms.

### How do I automatically list Boost Mobile phone deals on boostmobile.com?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/list_deals

### Is there a boostmobile.com API to list Boost Mobile phone deals?

You do not need one. "List Boost Mobile phone deals" drives the real boostmobile.com pages in a browser, so it works whether or not boostmobile.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to boostmobile.com?

No. It only uses pages of boostmobile.com that are reachable without signing in.

### Does it change anything on boostmobile.com, or only read data?

It only reads. It looks things up on boostmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boostmobile.com/list_deals
