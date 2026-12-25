# List Flying Tiger deals

Automatically list Flying Tiger deals on flyingtiger.com. List the products on the deals pages of Flying Tiger Copenhagen (flyingtiger.com), 48 at a time: each one's id, handle, name, link, picture, price, price before the discount, currency and stock. Reads the Last Chance page, or another deals page of the store by its id from tabs (Last Chance by category, a seasonal sale). Optional: the country to deliver to, for the names, prices and currency of its store. Returns the deals pages the store links to now in tabs; they change with each sale. A deals page can also list a few products at their regular price: their list price is null. Pass next_cursor back as cursor for the next products; it is null after the last ones. A deals page with no product gives an empty list.

- Site: flyingtiger.com
- Address: `reduck/flyingtiger.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flyingtiger.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the store, by its id from tabs (for example last-chance-home). Omit for the Last Chance page.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first.
- `country` (string, optional): The country to deliver to, as a two-letter code (IT, DE, GB): the deals, names, prices and currency are those of its store. One of AT, BE, CZ, DE, DK, EE, ES, FI, FR, GB, GR, HU, IE, IT, LT, LV, NL, NO, PL, PT, SE, SK. Omit for the site's default store, in English and in euros for Ireland.

## Output

- `tab` (string | null, required): The id of the deals page read. Null when the store links to no deals page.
- `url` (string, required)
- `tabs` (array, required): The deals pages the store links to on its home page.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required): The number of products the deals page lists, on all its pages.

## FAQ

### What does "List Flying Tiger deals" do?

List the products on the deals pages of Flying Tiger Copenhagen (flyingtiger.com), 48 at a time: each one's id, handle, name, link, picture, price, price before the discount, currency and stock. Reads the Last Chance page, or another deals page of the store by its id from tabs (Last Chance by category, a seasonal sale). Optional: the country to deliver to, for the names, prices and currency of its store. Returns the deals pages the store links to now in tabs; they change with each sale. A deals page can also list a few products at their regular price: their list price is null. Pass next_cursor back as cursor for the next products; it is null after the last ones. A deals page with no product gives an empty list.

### How do I automatically list Flying Tiger deals on flyingtiger.com?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/list_deals

### Is there a flyingtiger.com API to list Flying Tiger deals?

You do not need one. "List Flying Tiger deals" drives the real flyingtiger.com pages in a browser, so it works whether or not flyingtiger.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, country.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to flyingtiger.com?

No. It only uses pages of flyingtiger.com that are reachable without signing in.

### Does it change anything on flyingtiger.com, or only read data?

It only reads. It looks things up on flyingtiger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flyingtiger.com/list_deals
