# List Converse deals

Automatically list Converse deals on converse.com. List the products on sale in the US store of Converse (converse.com), one page at a time, from its sale page or one of its parts (women's, men's, kids' sale), given in tabs. Each deal has its id, name, link, price in US dollars, price before the discount, promotion line, pictures, badges and number of colors. When a card shows a range over its colors ("$49.97 - $85.00"), price is the first amount, price_max the second and list_price is null: only some of its colors are reduced, and Get Converse product gives the prices of one. Optional: the store's sort orders and filters (gender, shoe type, size, color, material), whose values are in filters. Pass next_cursor back as cursor for the next page; it is null on the last one. Cards show no rating, stock or delivery.

- Site: converse.com
- Address: `reduck/converse.com/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/converse.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/converse.com/list_deals
```

## Input

- `tab` (string, optional): A part of the sale, by its id from tabs, for example womens-sale. Omit for the whole sale.
- `sort` (string, optional): Sort order: Featured (the default), Newest-to-Oldest, price-low-to-high, price-high-to-low, turnto-ratings (ratings high to low).
- `limit` (integer, optional): Products per page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `filters` (array, optional): Filters as id:value, with the id of a group and the value of one of its options, from filters of an earlier call for the same tab: gender:Women, colorFamily:Black, price-refinement:$55 and Under. Values of one group are alternatives; different groups all apply. One price range at a time. A filter the store does not offer is refused.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The sale pages of the store's menu.
- `deals` (array, required)
- `filters` (array, required): The filters the store offers for these deals.
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required): The count the store shows. Null on a page past the last one.

## FAQ

### What does "List Converse deals" do?

List the products on sale in the US store of Converse (converse.com), one page at a time, from its sale page or one of its parts (women's, men's, kids' sale), given in tabs. Each deal has its id, name, link, price in US dollars, price before the discount, promotion line, pictures, badges and number of colors. When a card shows a range over its colors ("$49.97 - $85.00"), price is the first amount, price_max the second and list_price is null: only some of its colors are reduced, and Get Converse product gives the prices of one. Optional: the store's sort orders and filters (gender, shoe type, size, color, material), whose values are in filters. Pass next_cursor back as cursor for the next page; it is null on the last one. Cards show no rating, stock or delivery.

### How do I automatically list Converse deals on converse.com?

Ask an AI agent connected to Reduck to run reduck/converse.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/converse.com/list_deals

### Is there a converse.com API to list Converse deals?

You do not need one. "List Converse deals" drives the real converse.com pages in a browser, so it works whether or not converse.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, filters.

### What does it return?

It returns tab, url, tabs, deals, filters, next_cursor, total_results.

### Do I need to be logged in to converse.com?

No. It only uses pages of converse.com that are reachable without signing in.

### Does it change anything on converse.com, or only read data?

It only reads. It looks things up on converse.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/converse.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/converse.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/converse.com/list_deals
