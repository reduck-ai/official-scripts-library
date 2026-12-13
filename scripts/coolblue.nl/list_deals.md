# List Coolblue deals

Automatically list Coolblue deals on coolblue.nl. List the products on a deals page of Coolblue Netherlands (coolblue.nl), one page at a time: its page of all offers (Aanbiedingen) by default, or another deals page by its id from tabs, for example the offers of one category or the sale of the moment. Each deal has its product number, link, title, brand, picture, price and the reference price shown beside it in euros with what that price is (recommended price, or the price of the parts of a bundle), promotion label, rating out of 10, review count, stock text, delivery line and delivery cost. A product the page shows without a reference price has list_price null: its offer can be a cashback, a gift or a longer warranty, which promo_label names. Price is always the price to pay now for the new product: a cashback, a trade-in discount, a monthly price or a second-chance price does not change it. Pass next_cursor back as cursor for the next page, until it is null; the site shows at most 20 pages of a list. A deals page with no product today returns an empty list. A page that is not one of Coolblue's deals pages is refused. Second-chance (used) products are not included. Texts are in Dutch.

- Site: coolblue.nl
- Address: `reduck/coolblue.nl/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.nl/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example wasmachines/aanbieding. Omit for the page of all offers.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages that the shop's menu links to.
- `deals` (array, required): The products of this page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next products. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as the site counts them.

## FAQ

### What does "List Coolblue deals" do?

List the products on a deals page of Coolblue Netherlands (coolblue.nl), one page at a time: its page of all offers (Aanbiedingen) by default, or another deals page by its id from tabs, for example the offers of one category or the sale of the moment. Each deal has its product number, link, title, brand, picture, price and the reference price shown beside it in euros with what that price is (recommended price, or the price of the parts of a bundle), promotion label, rating out of 10, review count, stock text, delivery line and delivery cost. A product the page shows without a reference price has list_price null: its offer can be a cashback, a gift or a longer warranty, which promo_label names. Price is always the price to pay now for the new product: a cashback, a trade-in discount, a monthly price or a second-chance price does not change it. Pass next_cursor back as cursor for the next page, until it is null; the site shows at most 20 pages of a list. A deals page with no product today returns an empty list. A page that is not one of Coolblue's deals pages is refused. Second-chance (used) products are not included. Texts are in Dutch.

### How do I automatically list Coolblue deals on coolblue.nl?

Ask an AI agent connected to Reduck to run reduck/coolblue.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.nl/list_deals

### Is there a coolblue.nl API to list Coolblue deals?

You do not need one. "List Coolblue deals" drives the real coolblue.nl pages in a browser, so it works whether or not coolblue.nl offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to coolblue.nl?

No. It only uses pages of coolblue.nl that are reachable without signing in.

### Does it change anything on coolblue.nl, or only read data?

It only reads. It looks things up on coolblue.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.nl/list_deals
