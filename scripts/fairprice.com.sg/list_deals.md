# List FairPrice deals

Automatically list FairPrice deals on fairprice.com.sg. Lists the products of the Promotions page of FairPrice Singapore (www.fairprice.com.sg), one page of 20 at a time: for each product its id, name, brand, link, picture, pack size, price and price before the discount in SGD, the discount, the promotions on it (for example "Buy 3 At $6.95", "Spend $78 Save $2") with their end date, rating, review count and stock. tabs lists the promotion groups of the page (Price Slash Zone, Weekly Promotions, Flash deals...): pass an id from tabs as tab to read that group only. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page.

- Site: fairprice.com.sg
- Address: `reduck/fairprice.com.sg/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fairprice.com.sg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion group, from tabs of an earlier call, for example campaign-flash-sale. Leave it out for all the promotions.
- `cursor` (string, optional): next_cursor of an earlier call with the same tab, for the next page. Leave it out for the first page.

## Output

- `tab` (string | null, required): The id of the group read. Null for all the promotions.
- `page` (integer, required): The number of the page read, from 1.
- `tabs` (array, required): The promotion groups of the Promotions page.
- `deals` (array, required)
- `total` (integer, required): How many products the page lists, all pages together.
- `page_count` (integer, required): How many pages the site gives for the list (it gives at most 50).
- `next_cursor` (string | null, required): Pass it as cursor, with the same tab, for the next page. Null on the last page.

## FAQ

### What does "List FairPrice deals" do?

Lists the products of the Promotions page of FairPrice Singapore (www.fairprice.com.sg), one page of 20 at a time: for each product its id, name, brand, link, picture, pack size, price and price before the discount in SGD, the discount, the promotions on it (for example "Buy 3 At $6.95", "Spend $78 Save $2") with their end date, rating, review count and stock. tabs lists the promotion groups of the page (Price Slash Zone, Weekly Promotions, Flash deals...): pass an id from tabs as tab to read that group only. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page.

### How do I automatically list FairPrice deals on fairprice.com.sg?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/list_deals

### Is there a fairprice.com.sg API to list FairPrice deals?

You do not need one. "List FairPrice deals" drives the real fairprice.com.sg pages in a browser, so it works whether or not fairprice.com.sg offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, page, tabs, deals, total, page_count, next_cursor.

### Do I need to be logged in to fairprice.com.sg?

No. It only uses pages of fairprice.com.sg that are reachable without signing in.

### Does it change anything on fairprice.com.sg, or only read data?

It only reads. It looks things up on fairprice.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fairprice.com.sg/list_deals
