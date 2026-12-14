# List Sarenza deals

Automatically list Sarenza deals on sarenza.com. Lists the products of the promotion pages of Sarenza France (www.sarenza.com), 96 per page: name, brand, colour, link, picture, price and price before the discount in EUR, the discount label (for example -40%), the lowest price of the last 30 days, sizes and sellers. Without tab it reads the page of every promotion (Promo); tabs gives the promotion pages of the shop (Jusqu'à -50%, -15% dès 99€, Soldes, Black Friday... and their Femme, Homme, Enfant parts) by id. Pass next_cursor back as cursor for the next page. A product on a promotion page can have no discount of its own: its list_price is null.

- Site: sarenza.com
- Address: `reduck/sarenza.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sarenza.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sarenza.com/list_deals
```

## Input

- `tab` (string, optional): A promotion page by its id from tabs, for example promo2femme. Omit for the page of every promotion (promo).
- `sort` (string, optional): The order of the page: popularity (the site's default), price-low-to-high, price-high-to-low or novelty.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the page read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): Products of the page, all pages together.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `tab_name` (string | null, optional)
- `page_count` (integer, optional)

## FAQ

### What does "List Sarenza deals" do?

Lists the products of the promotion pages of Sarenza France (www.sarenza.com), 96 per page: name, brand, colour, link, picture, price and price before the discount in EUR, the discount label (for example -40%), the lowest price of the last 30 days, sizes and sellers. Without tab it reads the page of every promotion (Promo); tabs gives the promotion pages of the shop (Jusqu'à -50%, -15% dès 99€, Soldes, Black Friday... and their Femme, Homme, Enfant parts) by id. Pass next_cursor back as cursor for the next page. A product on a promotion page can have no discount of its own: its list_price is null.

### How do I automatically list Sarenza deals on sarenza.com?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/list_deals

### Is there a sarenza.com API to list Sarenza deals?

You do not need one. "List Sarenza deals" drives the real sarenza.com pages in a browser, so it works whether or not sarenza.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, tab_name, page_count, next_cursor.

### Do I need to be logged in to sarenza.com?

No. It only uses pages of sarenza.com that are reachable without signing in.

### Does it change anything on sarenza.com, or only read data?

It only reads. It looks things up on sarenza.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sarenza.com/list_deals
