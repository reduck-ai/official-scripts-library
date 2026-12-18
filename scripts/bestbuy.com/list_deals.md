# List Best Buy deals

Automatically list Best Buy deals on bestbuy.com. List the products Best Buy (US) sells below their regular price, from its deals pages, one page of 18 at a time: without a tab, its All Electronics Deals page; with a tab, one of its deals pages by the id from tabs (Apple, TV & Home Theater, Computers & Tablets, Headphones and the others Best Buy lists). Each deal gives its SKU, name, link, image, brand, model, price, regular price and savings, the deal label Best Buy prints under the price and its end, badges, rating, review count, condition, whether Best Buy or a Marketplace seller sells it, and the shipping line for a US ZIP code (its price and date). Returns the tab read, the tabs Best Buy offers, the total count and whether there is a next page. Tabs change with Best Buy's sales events. A page past the last one returns no deals and no next page.

- Site: bestbuy.com
- Address: `reduck/bestbuy.com/list_deals`
- Updated: 2026-12-17 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestbuy.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestbuy.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs (for example pcmcat1688758488330 for Apple). Omit for All Electronics Deals.
- `page` (integer, optional): Result page, 18 deals a page. has_next_page says when to stop.
- `zipCode` (string, optional): US ZIP code the shipping line of each deal (shipping_price, delivery) is for.

## Output

- `tab` (object, required): The deals page read.
- `page` (integer, required)
- `tabs` (array, required): The deals pages Best Buy lists on this page, each with the id that tab takes. Empty when the page lists none.
- `deals` (array, required): The products of this page, in page order, sponsored slots included.
- `currency` (string, required): ISO 4217 code of every price: USD.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `zipCode` (string, optional)

## FAQ

### What does "List Best Buy deals" do?

List the products Best Buy (US) sells below their regular price, from its deals pages, one page of 18 at a time: without a tab, its All Electronics Deals page; with a tab, one of its deals pages by the id from tabs (Apple, TV & Home Theater, Computers & Tablets, Headphones and the others Best Buy lists). Each deal gives its SKU, name, link, image, brand, model, price, regular price and savings, the deal label Best Buy prints under the price and its end, badges, rating, review count, condition, whether Best Buy or a Marketplace seller sells it, and the shipping line for a US ZIP code (its price and date). Returns the tab read, the tabs Best Buy offers, the total count and whether there is a next page. Tabs change with Best Buy's sales events. A page past the last one returns no deals and no next page.

### How do I automatically list Best Buy deals on bestbuy.com?

Ask an AI agent connected to Reduck to run reduck/bestbuy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.com/list_deals

### Is there a bestbuy.com API to list Best Buy deals?

You do not need one. "List Best Buy deals" drives the real bestbuy.com pages in a browser, so it works whether or not bestbuy.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, zipCode.

### What does it return?

It returns tab, page, tabs, deals, zipCode, currency, has_next_page, total_results.

### Do I need to be logged in to bestbuy.com?

No. It only uses pages of bestbuy.com that are reachable without signing in.

### Does it change anything on bestbuy.com, or only read data?

It only reads. It looks things up on bestbuy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestbuy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestbuy.com/list_deals
