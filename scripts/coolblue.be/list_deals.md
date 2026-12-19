# List Coolblue Belgium deals

Automatically list Coolblue Belgium deals on coolblue.be. List the products on a deals page of Coolblue Belgium (coolblue.be), on its Dutch pages, one page at a time: its page of all offers (Aanbiedingen) by default, or another deals page by its id from tabs, for example the offers of one category or the sale of the moment. Each deal has its product number, link, title, brand, picture, price and the reference price shown beside it in euros with what that price is, promotion label, sale badge, rating out of 10, review count, stock text and delivery line. A product the page shows without a reference price has list_price null: its offer can be a cashback, a gift or a longer warranty, which promo_label names. Pass next_cursor back as cursor for the next page, until it is null. A page that is not one of Coolblue's deals pages is refused.

- Site: coolblue.be
- Address: `reduck/coolblue.be/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.be/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example laptops/eindejaarsknallers. Omit for the page of all offers.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages that the shop's menu links to.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required): 0 for an empty deals page; null otherwise when the page gives no count in its data.

## FAQ

### What does "List Coolblue Belgium deals" do?

List the products on a deals page of Coolblue Belgium (coolblue.be), on its Dutch pages, one page at a time: its page of all offers (Aanbiedingen) by default, or another deals page by its id from tabs, for example the offers of one category or the sale of the moment. Each deal has its product number, link, title, brand, picture, price and the reference price shown beside it in euros with what that price is, promotion label, sale badge, rating out of 10, review count, stock text and delivery line. A product the page shows without a reference price has list_price null: its offer can be a cashback, a gift or a longer warranty, which promo_label names. Pass next_cursor back as cursor for the next page, until it is null. A page that is not one of Coolblue's deals pages is refused.

### How do I automatically list Coolblue Belgium deals on coolblue.be?

Ask an AI agent connected to Reduck to run reduck/coolblue.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.be/list_deals

### Is there a coolblue.be API to list Coolblue Belgium deals?

You do not need one. "List Coolblue Belgium deals" drives the real coolblue.be pages in a browser, so it works whether or not coolblue.be offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to coolblue.be?

No. It only uses pages of coolblue.be that are reachable without signing in.

### Does it change anything on coolblue.be, or only read data?

It only reads. It looks things up on coolblue.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.be/list_deals
