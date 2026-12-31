# List CASETiFY deals

Automatically list CASETiFY deals on casetify.com. List the products CASETiFY (casetify.com) sells below their regular price: its Sets and Bundles, one page of up to 48 at a time, in the site's order. Each deal has its name, link (Get CASETiFY product takes it), price, struck-through price, picture and badge, such as BEST DEAL. tabs lists the deals pages: all the sets, or one kind of them, such as Value Sets; pass one of its ids as tab to read that page. CASETiFY's other savings are discount codes for the whole shop, which promotions gives in the site's words when it runs them. A product of the page with no struck-through price has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices and currency are those of the country the browser is in: store_country names it.

- Site: casetify.com
- Address: `reduck/casetify.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casetify.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casetify.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example "Value Sets". Omit for all the sets and bundles.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string, optional)
- `currency` (string | null, optional)
- `promotions` (array, optional): The announcements in the bar at the top of the page, with their discount codes.
- `store_country` (string | null, optional): The country (code) whose prices the site shows.

## FAQ

### What does "List CASETiFY deals" do?

List the products CASETiFY (casetify.com) sells below their regular price: its Sets and Bundles, one page of up to 48 at a time, in the site's order. Each deal has its name, link (Get CASETiFY product takes it), price, struck-through price, picture and badge, such as BEST DEAL. tabs lists the deals pages: all the sets, or one kind of them, such as Value Sets; pass one of its ids as tab to read that page. CASETiFY's other savings are discount codes for the whole shop, which promotions gives in the site's words when it runs them. A product of the page with no struck-through price has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices and currency are those of the country the browser is in: store_country names it.

### How do I automatically list CASETiFY deals on casetify.com?

Ask an AI agent connected to Reduck to run reduck/casetify.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casetify.com/list_deals

### Is there a casetify.com API to list CASETiFY deals?

You do not need one. "List CASETiFY deals" drives the real casetify.com pages in a browser, so it works whether or not casetify.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, promotions, next_cursor, store_country.

### Do I need to be logged in to casetify.com?

No. It only uses pages of casetify.com that are reachable without signing in.

### Does it change anything on casetify.com, or only read data?

It only reads. It looks things up on casetify.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casetify.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casetify.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casetify.com/list_deals
