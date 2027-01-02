# List Costco Australia deals

Automatically list Costco Australia deals on costco.com.au. List the reduced products of Costco Australia (costco.com.au), one page of 48 products of its Hot Buys at a time, or of another offers page by its id from tabs (for example Last Chance or a sale of the moment). Each deal gives what its card shows: product id, name, link, price in Australian dollars, list_price (the price before the saving), promo (the saving line, for example "Save $130.00", already in price) with its last day, coupon (an offer that is not in price), unit price, picture, badges, rating, review count, delivery line, and the minimum and maximum purchase. An offers page also lists products without a price before a saving and products whose price only signed-in members see: these are left out, so a page can give fewer than 48 deals, or none. Returns tabs, the offers pages the site links to, total_products (the products of the offers page, reduced or not) and has_next_page. When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.com.au
- Address: `reduck/costco.com.au/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.com.au/list_deals
```

## Input

- `tab` (string, optional): The id of an offers page, from tabs. hot-buys by default.
- `page` (integer, optional): Page of 48 products, starting at 1. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): The currency of the shop: AUD.
- `has_next_page` (boolean, required)
- `total_products` (integer | null, required): The products of the offers page, reduced or not. Null past the last page, where Costco counts none.

## FAQ

### What does "List Costco Australia deals" do?

List the reduced products of Costco Australia (costco.com.au), one page of 48 products of its Hot Buys at a time, or of another offers page by its id from tabs (for example Last Chance or a sale of the moment). Each deal gives what its card shows: product id, name, link, price in Australian dollars, list_price (the price before the saving), promo (the saving line, for example "Save $130.00", already in price) with its last day, coupon (an offer that is not in price), unit price, picture, badges, rating, review count, delivery line, and the minimum and maximum purchase. An offers page also lists products without a price before a saving and products whose price only signed-in members see: these are left out, so a page can give fewer than 48 deals, or none. Returns tabs, the offers pages the site links to, total_products (the products of the offers page, reduced or not) and has_next_page. When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically list Costco Australia deals on costco.com.au?

Ask an AI agent connected to Reduck to run reduck/costco.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com.au/list_deals

### Is there a costco.com.au API to list Costco Australia deals?

You do not need one. "List Costco Australia deals" drives the real costco.com.au pages in a browser, so it works whether or not costco.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_products.

### Do I need to be logged in to costco.com.au?

No. It only uses pages of costco.com.au that are reachable without signing in.

### Does it change anything on costco.com.au, or only read data?

It only reads. It looks things up on costco.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.com.au/list_deals
