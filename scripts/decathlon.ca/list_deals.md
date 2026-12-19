# List Decathlon Canada deals

Automatically list Decathlon Canada deals on decathlon.ca. List the products of a deals page of Decathlon Canada (decathlon.ca, English site), 40 at a time, in the site's order. The default is Clearance, the shop's deals page in its menu. tabs lists the deals pages the site links from it (for example Boxing Day, women's, men's, kids', camping clearance), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Canada product takes the link), name, brand, pictures, price and the price before the discount in Canadian dollars before taxes as the site shows them, the discount, the dates of the promotion, badges, rating, review count, seller and sizes. Pass next_cursor back as cursor for the next page; it is null on the last page. A tab that does not exist is refused with an error that says so.

- Site: decathlon.ca
- Address: `reduck/decathlon.ca/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs of an earlier run (for example "boxing-day" or "camping-clearance"). Omit for Clearance, the main deals page.
- `cursor` (string, optional): next_cursor of the previous page, to read the next one.

## Output

- `tab` (string, required): The id of the deals page read: clearance for the main one.
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): CAD.
- `next_cursor` (string | null, required)
- `total_results` (integer | null, required)
- `page_url` (string, optional)

## FAQ

### What does "List Decathlon Canada deals" do?

List the products of a deals page of Decathlon Canada (decathlon.ca, English site), 40 at a time, in the site's order. The default is Clearance, the shop's deals page in its menu. tabs lists the deals pages the site links from it (for example Boxing Day, women's, men's, kids', camping clearance), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Canada product takes the link), name, brand, pictures, price and the price before the discount in Canadian dollars before taxes as the site shows them, the discount, the dates of the promotion, badges, rating, review count, seller and sizes. Pass next_cursor back as cursor for the next page; it is null on the last page. A tab that does not exist is refused with an error that says so.

### How do I automatically list Decathlon Canada deals on decathlon.ca?

Ask an AI agent connected to Reduck to run reduck/decathlon.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/list_deals

### Is there a decathlon.ca API to list Decathlon Canada deals?

You do not need one. "List Decathlon Canada deals" drives the real decathlon.ca pages in a browser, so it works whether or not decathlon.ca offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, tabs, deals, currency, page_url, next_cursor, total_results.

### Do I need to be logged in to decathlon.ca?

No. It only uses pages of decathlon.ca that are reachable without signing in.

### Does it change anything on decathlon.ca, or only read data?

It only reads. It looks things up on decathlon.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ca/list_deals
