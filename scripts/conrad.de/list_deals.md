# List Conrad deals

Automatically list Conrad deals on conrad.de. List the deals of Conrad Germany (conrad.de, the German store): the products of its sale page, each with its Conrad product id, name, link, picture, price now, price before the discount, discount badge, delivery line and the section it is in. tabs gives the other places with deals: the listing of every reduced product of the shop, and the listings the sale page links to (reduced products of a category, top 100 lists, clearance). Pass an id of tabs as tab to read that place, up to 90 products a page: each product then also has its brand, seller, stock and shipping price. Prices are those of private customers, in euros with VAT. A listing can hold a product with no price before a discount: its list_price is null. The tabs change with the sales; one that is gone fails with an error that says so.

- Site: conrad.de
- Address: `reduck/conrad.de/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conrad.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conrad.de/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs of an earlier call. Omit for Conrad's sale page.
- `page` (integer, optional): The page of a tab that lists products, from 1: up to 90 products a page. The sale page has one page.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The places with deals. Given with the sale page, empty when a tab is read.
- `deals` (array, required)
- `total` (integer | null, required): How many products the place lists, all pages together.

## FAQ

### What does "List Conrad deals" do?

List the deals of Conrad Germany (conrad.de, the German store): the products of its sale page, each with its Conrad product id, name, link, picture, price now, price before the discount, discount badge, delivery line and the section it is in. tabs gives the other places with deals: the listing of every reduced product of the shop, and the listings the sale page links to (reduced products of a category, top 100 lists, clearance). Pass an id of tabs as tab to read that place, up to 90 products a page: each product then also has its brand, seller, stock and shipping price. Prices are those of private customers, in euros with VAT. A listing can hold a product with no price before a discount: its list_price is null. The tabs change with the sales; one that is gone fails with an error that says so.

### How do I automatically list Conrad deals on conrad.de?

Ask an AI agent connected to Reduck to run reduck/conrad.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conrad.de/list_deals

### Is there a conrad.de API to list Conrad deals?

You do not need one. "List Conrad deals" drives the real conrad.de pages in a browser, so it works whether or not conrad.de offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total.

### Do I need to be logged in to conrad.de?

No. It only uses pages of conrad.de that are reachable without signing in.

### Does it change anything on conrad.de, or only read data?

It only reads. It looks things up on conrad.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conrad.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conrad.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conrad.de/list_deals
