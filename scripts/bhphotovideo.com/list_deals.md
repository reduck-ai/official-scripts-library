# List B&H deals

Automatically list B&H deals on bhphotovideo.com. List the products of B&H Photo Video's deals page (bhphotovideo.com), in the site's order, one page at a time. The first page of the default view starts with the Deal Zone, the short-lived deals B&H puts above its list. tabs lists the deals page of each department (for example Photography or Computers), and tab reads one of them by its id, without the Deal Zone, which is the same on every page. Each deal has its item id and link (Get B&H product takes the id), title, picture, price and struck-through price in US dollars, the saving as B&H writes it, the end of the deal when shown, badges, rating, review count, condition, stock and delivery lines, and the used offer of the same product. A product with no struck-through price has a null list_price. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online.

- Site: bhphotovideo.com
- Address: `reduck/bhphotovideo.com/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bhphotovideo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bhphotovideo.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for all the deals.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals tab read.
- `url` (string, required)
- `tabs` (array, required): The deals pages of B&H, one per department.
- `deals` (array, required): The products of the page, in B&H's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products in the list of this tab, as B&H states it.

## FAQ

### What does "List B&H deals" do?

List the products of B&H Photo Video's deals page (bhphotovideo.com), in the site's order, one page at a time. The first page of the default view starts with the Deal Zone, the short-lived deals B&H puts above its list. tabs lists the deals page of each department (for example Photography or Computers), and tab reads one of them by its id, without the Deal Zone, which is the same on every page. Each deal has its item id and link (Get B&H product takes the id), title, picture, price and struck-through price in US dollars, the saving as B&H writes it, the end of the deal when shown, badges, rating, review count, condition, stock and delivery lines, and the used offer of the same product. A product with no struck-through price has a null list_price. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online.

### How do I automatically list B&H deals on bhphotovideo.com?

Ask an AI agent connected to Reduck to run reduck/bhphotovideo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bhphotovideo.com/list_deals

### Is there a bhphotovideo.com API to list B&H deals?

You do not need one. "List B&H deals" drives the real bhphotovideo.com pages in a browser, so it works whether or not bhphotovideo.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to bhphotovideo.com?

No. It only uses pages of bhphotovideo.com that are reachable without signing in.

### Does it change anything on bhphotovideo.com, or only read data?

It only reads. It looks things up on bhphotovideo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bhphotovideo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bhphotovideo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bhphotovideo.com/list_deals
