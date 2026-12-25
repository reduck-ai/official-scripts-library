# List Bershka deals

Automatically list Bershka deals on bershka.com. List the products that Bershka (bershka.com) sells now below their earlier price, from the sale and promotion lists of its menu, with the site's own filter for discounts: each with its id, name, link, picture, price, price before the reduction, discount in percent and stock state of each size. Give a country to read its store, with its prices and currency; the default is France. tabs gives the lists of the menu (women and men, by type of clothes during a sale): pass the id of one as tab to read it; without it, the first one is read. A page covers 32 reduced products and can hold fewer, as the site hides those that are sold out: pass next_cursor back as cursor until it is null. A list with no reduced product yet gives no deals.

- Site: bershka.com
- Address: `reduck/bershka.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bershka.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bershka.com/list_deals
```

## Input

- `tab` (string, optional): A list of the menu, by its id from tabs. Omit for the first one.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `country` (string, optional): Country to shop from and deliver to, as a two-letter code such as FR, ES, GB or TN: the store of that country, with its prices and currency. Default: France.

## Output

- `tab` (string | null, required): Id of the list that was read. Null when the menu has no sale or promotion list.
- `url` (string, required): The store that was read.
- `tabs` (array, required): The sale and promotion lists of the menu.
- `deals` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next page. Null on the last page.

## FAQ

### What does "List Bershka deals" do?

List the products that Bershka (bershka.com) sells now below their earlier price, from the sale and promotion lists of its menu, with the site's own filter for discounts: each with its id, name, link, picture, price, price before the reduction, discount in percent and stock state of each size. Give a country to read its store, with its prices and currency; the default is France. tabs gives the lists of the menu (women and men, by type of clothes during a sale): pass the id of one as tab to read it; without it, the first one is read. A page covers 32 reduced products and can hold fewer, as the site hides those that are sold out: pass next_cursor back as cursor until it is null. A list with no reduced product yet gives no deals.

### How do I automatically list Bershka deals on bershka.com?

Ask an AI agent connected to Reduck to run reduck/bershka.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bershka.com/list_deals

### Is there a bershka.com API to list Bershka deals?

You do not need one. "List Bershka deals" drives the real bershka.com pages in a browser, so it works whether or not bershka.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, country.

### What does it return?

It returns tab, url, tabs, deals, currency, next_cursor.

### Do I need to be logged in to bershka.com?

No. It only uses pages of bershka.com that are reachable without signing in.

### Does it change anything on bershka.com, or only read data?

It only reads. It looks things up on bershka.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bershka.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bershka.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bershka.com/list_deals
