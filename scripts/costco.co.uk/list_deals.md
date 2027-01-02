# List Costco UK deals

Automatically list Costco UK deals on costco.co.uk. List the reduced products of Costco UK (costco.co.uk), one page of 48 products of its Hot Buys at a time, or of another offers page by its id from tabs (for example Grocery Hot Buys, Last Chance or a sale of the moment). Each deal gives what its card shows: product id, name, link, price in pounds (price_is_from is true when the card says "Starting at"), list_price (the price before the saving), promo (the saving line, for example "After £8.00 OFF", already in price), coupon (a further reduction that is not in price, for example "A further £130 reduction automatically applied at checkout"), unit price, picture, rating, review count and delivery line. An offers page also lists products without a reduction and products whose price only signed-in members see: these are left out, so a page can give fewer than 48 deals, or none. Returns tabs, the offers pages the site links to, total_products (the products of the offers page, reduced or not) and has_next_page. When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.co.uk
- Address: `reduck/costco.co.uk/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/list_deals
```

## Input

- `tab` (string, optional): The id of an offers page, from tabs. Hot-Buys by default.
- `page` (integer, optional): Page of 48 products, starting at 1. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): The currency of the shop: GBP.
- `has_next_page` (boolean, required)
- `total_products` (integer | null, required): The products of the offers page, reduced or not. Null past the last page, where Costco counts none.

## FAQ

### What does "List Costco UK deals" do?

List the reduced products of Costco UK (costco.co.uk), one page of 48 products of its Hot Buys at a time, or of another offers page by its id from tabs (for example Grocery Hot Buys, Last Chance or a sale of the moment). Each deal gives what its card shows: product id, name, link, price in pounds (price_is_from is true when the card says "Starting at"), list_price (the price before the saving), promo (the saving line, for example "After £8.00 OFF", already in price), coupon (a further reduction that is not in price, for example "A further £130 reduction automatically applied at checkout"), unit price, picture, rating, review count and delivery line. An offers page also lists products without a reduction and products whose price only signed-in members see: these are left out, so a page can give fewer than 48 deals, or none. Returns tabs, the offers pages the site links to, total_products (the products of the offers page, reduced or not) and has_next_page. When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically list Costco UK deals on costco.co.uk?

Ask an AI agent connected to Reduck to run reduck/costco.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/list_deals

### Is there a costco.co.uk API to list Costco UK deals?

You do not need one. "List Costco UK deals" drives the real costco.co.uk pages in a browser, so it works whether or not costco.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_products.

### Do I need to be logged in to costco.co.uk?

No. It only uses pages of costco.co.uk that are reachable without signing in.

### Does it change anything on costco.co.uk, or only read data?

It only reads. It looks things up on costco.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.co.uk/list_deals
