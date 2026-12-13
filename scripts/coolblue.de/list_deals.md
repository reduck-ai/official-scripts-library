# List Coolblue Germany deals

Automatically list Coolblue Germany deals on coolblue.de. List the products on a deals page of Coolblue Germany (coolblue.de), one page at a time: its page of all offers (Angebote) by default, or another deals page by its id from tabs, for example the offers of one category or the sale of the moment. Each deal has its product number, link, title, brand, picture, price and the reference price shown beside it in euros with what that price is (recommended price, or the price of the parts of a bundle), promotion label, rating out of 10, review count, stock or delivery text, delivery line and delivery cost. A product the page shows without a reference price has list_price null: its offer can be a cashback, a gift or a longer warranty, which promo_label names. Price is always the price to pay now for the new product: a cashback, a monthly price or a second-chance price does not change it. Pass next_cursor back as cursor for the next page, until it is null; a page after the last one returns an empty list. A page that is not one of Coolblue's deals pages is refused. Second-chance (used) products are not included. Texts are in German.

- Site: coolblue.de
- Address: `reduck/coolblue.de/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.de/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example waschmaschinen/angebot. Omit for the page of all offers.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages that the shop's menu links to.
- `deals` (array, required): The products of this page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next products. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as the site counts them. Null after the last page.

## FAQ

### What does "List Coolblue Germany deals" do?

List the products on a deals page of Coolblue Germany (coolblue.de), one page at a time: its page of all offers (Angebote) by default, or another deals page by its id from tabs, for example the offers of one category or the sale of the moment. Each deal has its product number, link, title, brand, picture, price and the reference price shown beside it in euros with what that price is (recommended price, or the price of the parts of a bundle), promotion label, rating out of 10, review count, stock or delivery text, delivery line and delivery cost. A product the page shows without a reference price has list_price null: its offer can be a cashback, a gift or a longer warranty, which promo_label names. Price is always the price to pay now for the new product: a cashback, a monthly price or a second-chance price does not change it. Pass next_cursor back as cursor for the next page, until it is null; a page after the last one returns an empty list. A page that is not one of Coolblue's deals pages is refused. Second-chance (used) products are not included. Texts are in German.

### How do I automatically list Coolblue Germany deals on coolblue.de?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/list_deals

### Is there a coolblue.de API to list Coolblue Germany deals?

You do not need one. "List Coolblue Germany deals" drives the real coolblue.de pages in a browser, so it works whether or not coolblue.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to coolblue.de?

No. It only uses pages of coolblue.de that are reachable without signing in.

### Does it change anything on coolblue.de, or only read data?

It only reads. It looks things up on coolblue.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.de/list_deals
