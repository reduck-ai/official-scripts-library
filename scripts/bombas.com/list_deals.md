# List Bombas deals

Automatically list Bombas deals on bombas.com. List the products that the Bombas US store (bombas.com) sells below their regular price, from the deals pages of its menu (packs of socks, underwear and T-shirts for women, men and kids). Each deal gives its name, link, price and struck price in USD, the discount as the store writes it ("10% Pack Savings"), colors and picture. Without tab, it reads the women's packs; tabs lists the other deals pages, and the id of one goes in tab. Pass next_cursor back as cursor for the next products; it is null at the end of the list. A deals page the menu does not have fails with an error.

- Site: bombas.com
- Address: `reduck/bombas.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, e.g. mens-pack-discounts. Default: the first of the menu, the women's packs.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first products.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages of the menu.
- `deals` (array, required)
- `total` (integer, required): Number of products of the deals page.
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Bombas deals" do?

List the products that the Bombas US store (bombas.com) sells below their regular price, from the deals pages of its menu (packs of socks, underwear and T-shirts for women, men and kids). Each deal gives its name, link, price and struck price in USD, the discount as the store writes it ("10% Pack Savings"), colors and picture. Without tab, it reads the women's packs; tabs lists the other deals pages, and the id of one goes in tab. Pass next_cursor back as cursor for the next products; it is null at the end of the list. A deals page the menu does not have fails with an error.

### How do I automatically list Bombas deals on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/list_deals

### Is there a bombas.com API to list Bombas deals?

You do not need one. "List Bombas deals" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It only reads. It looks things up on bombas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/list_deals
