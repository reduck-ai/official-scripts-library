# List Coolshop.dk deals

Automatically list Coolshop.dk deals on coolshop.dk. List the products Coolshop.dk (Denmark) sells below their earlier price, biggest saving first, up to 20 at a time: id, name, link, price in Danish kroner, price before the discount, discount badge, other badges, picture, stock line, delivery line with its cost, rating and review count. Without tab it reads the shop's Outlet. tabs gives the shop's other deals pages of the day (the outlet of each department, the sales on its home page, and all products of the shop with the reduced ones first): pass the id of one as tab to read it instead. Pass next_cursor back as cursor for the next products; the list ends at the last reduced product of the page, and next_cursor is then null. The shop can place a product with no earlier price among the reduced ones: its list_price is null. deals is empty when a sale has no reduced product today. total_products counts every product of the page, reduced or not. A deals page that has ended is refused.

- Site: coolshop.dk
- Address: `reduck/coolshop.dk/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolshop.dk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Default: the shop's Outlet.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first products.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The heading of the deals page.
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_products` (integer, required)

## FAQ

### What does "List Coolshop.dk deals" do?

List the products Coolshop.dk (Denmark) sells below their earlier price, biggest saving first, up to 20 at a time: id, name, link, price in Danish kroner, price before the discount, discount badge, other badges, picture, stock line, delivery line with its cost, rating and review count. Without tab it reads the shop's Outlet. tabs gives the shop's other deals pages of the day (the outlet of each department, the sales on its home page, and all products of the shop with the reduced ones first): pass the id of one as tab to read it instead. Pass next_cursor back as cursor for the next products; the list ends at the last reduced product of the page, and next_cursor is then null. The shop can place a product with no earlier price among the reduced ones: its list_price is null. deals is empty when a sale has no reduced product today. total_products counts every product of the page, reduced or not. A deals page that has ended is refused.

### How do I automatically list Coolshop.dk deals on coolshop.dk?

Ask an AI agent connected to Reduck to run reduck/coolshop.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/list_deals

### Is there a coolshop.dk API to list Coolshop.dk deals?

You do not need one. "List Coolshop.dk deals" drives the real coolshop.dk pages in a browser, so it works whether or not coolshop.dk offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, currency, next_cursor, total_products.

### Do I need to be logged in to coolshop.dk?

No. It only uses pages of coolshop.dk that are reachable without signing in.

### Does it change anything on coolshop.dk, or only read data?

It only reads. It looks things up on coolshop.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolshop.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolshop.dk/list_deals
