# List CSMobiles deals

Automatically list CSMobiles deals on csmobiles.com. Lists the products that csmobiles.com (a Spanish electronics shop, prices in EUR) sells below their regular price, from its "Ofertas" page: id, name, link, picture, price, price before the discount and the discount. One page of the list at a time (`page`). `tabs` gives the deals pages of the shop, with the id to pass back as `tab`. When the shop has no reduced product, `deals` is empty and `total` is 0.

- Site: csmobiles.com
- Address: `reduck/csmobiles.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csmobiles.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id from `tabs`: "ofertas" is the shop's page of reduced products.
- `page` (integer, optional): The page of the list to read (the shop shows 24 products a page).

## Output

- `tab` (string, required): The id of the deals page read.
- `page` (integer, required)
- `tabs` (array, required): The deals pages of the shop.
- `deals` (array, required)
- `pages` (integer, required): The number of pages of the list.
- `total` (integer, required): The number of reduced products the shop lists.

## FAQ

### What does "List CSMobiles deals" do?

Lists the products that csmobiles.com (a Spanish electronics shop, prices in EUR) sells below their regular price, from its "Ofertas" page: id, name, link, picture, price, price before the discount and the discount. One page of the list at a time (`page`). `tabs` gives the deals pages of the shop, with the id to pass back as `tab`. When the shop has no reduced product, `deals` is empty and `total` is 0.

### How do I automatically list CSMobiles deals on csmobiles.com?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/list_deals

### Is there a csmobiles.com API to list CSMobiles deals?

You do not need one. "List CSMobiles deals" drives the real csmobiles.com pages in a browser, so it works whether or not csmobiles.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, pages, total.

### Do I need to be logged in to csmobiles.com?

No. It only uses pages of csmobiles.com that are reachable without signing in.

### Does it change anything on csmobiles.com, or only read data?

It only reads. It looks things up on csmobiles.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csmobiles.com/list_deals
