# List Typology deals

Automatically list Typology deals on typology.com. List the reduced products of one collection of Typology's French store (www.typology.com, EUR), 30 products per call. By default it reads "Dernière chance" (the products leaving the range); pass a tab id from tabs to read another collection of the menu (Duos, trios & kits, Coffrets cadeaux, a skin care category). A bundle is a deal when it costs less than its items bought one by one (the page says "Vous faites une économie de ..."): price is the bundle price, list_price the sum of its items, savings the difference the site gives. A product is a deal when one of its variants has a reduced price. Each deal has its URL, name, labels, stock, rating and picture. Returns the collections of the menu in tabs and the number of products of the collection in total. Pass next_cursor back as cursor for the next 30 products; it is null at the end. deals is empty when no product of the 30 is reduced.

- Site: typology.com
- Address: `reduck/typology.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/typology.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/typology.com/list_deals
```

## Input

- `tab` (string, optional): A collection of the site's menu, by its id from tabs (for example duos-trios-et-kits or coffrets-cadeaux). The default, derniere-chance, is the page of the products leaving the range.
- `cursor` (integer, optional): next_cursor of the previous call: the position of the first product of the collection to read; 0 for the first.

## Output

- `tab` (string, required): Id of the collection read.
- `url` (string, required): Page of the collection.
- `tabs` (array, required): The collections of the site's menu, in menu order.
- `deals` (array, required): The reduced products among the products read, in the order of the collection.
- `total` (integer, required): Number of products in the collection, reduced or not.
- `tab_label` (string, required): Name of the collection in the site's menu.
- `next_cursor` (integer | null, required): Pass it as cursor to read the next 30 products of the collection. Null when this call read the last ones.

## FAQ

### What does "List Typology deals" do?

List the reduced products of one collection of Typology's French store (www.typology.com, EUR), 30 products per call. By default it reads "Dernière chance" (the products leaving the range); pass a tab id from tabs to read another collection of the menu (Duos, trios & kits, Coffrets cadeaux, a skin care category). A bundle is a deal when it costs less than its items bought one by one (the page says "Vous faites une économie de ..."): price is the bundle price, list_price the sum of its items, savings the difference the site gives. A product is a deal when one of its variants has a reduced price. Each deal has its URL, name, labels, stock, rating and picture. Returns the collections of the menu in tabs and the number of products of the collection in total. Pass next_cursor back as cursor for the next 30 products; it is null at the end. deals is empty when no product of the 30 is reduced.

### How do I automatically list Typology deals on typology.com?

Ask an AI agent connected to Reduck to run reduck/typology.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/list_deals

### Is there a typology.com API to list Typology deals?

You do not need one. "List Typology deals" drives the real typology.com pages in a browser, so it works whether or not typology.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, tab_label, next_cursor.

### Do I need to be logged in to typology.com?

No. It only uses pages of typology.com that are reachable without signing in.

### Does it change anything on typology.com, or only read data?

It only reads. It looks things up on typology.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/typology.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/typology.com/list_deals
