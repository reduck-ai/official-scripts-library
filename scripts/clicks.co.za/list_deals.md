# List Clicks deals

Automatically list Clicks deals on clicks.co.za. List the products on promotion at Clicks (clicks.co.za), the South African pharmacy, health and beauty retailer, one page at a time. Without tab, the script reads Discount Offers, the site's own list of products sold below their regular price. tabs lists the promotion pages the site offers now, by category (Beauty, Baby, Electrical) and by type of offer (3 for 2, bulk offers, buy one get one free), each with the id to pass as tab. Each product has its price in rand, its list_price (the regular price, which the site holds in its data but does not draw on the card), pictures, delivery line and rating. An offer on several items, such as 3 for 2, leaves the price as it is: its products have a null list_price, and promotion_url gives the products of the offer. Pass next_cursor back as cursor for the next page; it is null on the last one. A promotion with no product today returns an empty list.

- Site: clicks.co.za
- Address: `reduck/clicks.co.za/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/clicks.co.za/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/list_deals
```

## Input

- `tab` (string, optional): A promotion page, by its id from tabs. Omit for Discount Offers.
- `sort` (string, optional): Sort order of the site. A cursor keeps the order of its first page.
- `cursor` (string, optional): next_cursor of the previous page. It already names its promotion: leave tab out.
- `per_page` (integer, optional): Products per page, as the site offers them. A cursor keeps the size of its first page.

## Output

- `tab` (string | null, required): The id of the promotion read. Null for a page read by its cursor.
- `url` (string, required)
- `tabs` (array | null, required): Null when the site's promotions page could not be read.
- `deals` (array, required)
- `next_cursor` (string | null, required)
- `title` (string | null, optional)

## FAQ

### What does "List Clicks deals" do?

List the products on promotion at Clicks (clicks.co.za), the South African pharmacy, health and beauty retailer, one page at a time. Without tab, the script reads Discount Offers, the site's own list of products sold below their regular price. tabs lists the promotion pages the site offers now, by category (Beauty, Baby, Electrical) and by type of offer (3 for 2, bulk offers, buy one get one free), each with the id to pass as tab. Each product has its price in rand, its list_price (the regular price, which the site holds in its data but does not draw on the card), pictures, delivery line and rating. An offer on several items, such as 3 for 2, leaves the price as it is: its products have a null list_price, and promotion_url gives the products of the offer. Pass next_cursor back as cursor for the next page; it is null on the last one. A promotion with no product today returns an empty list.

### How do I automatically list Clicks deals on clicks.co.za?

Ask an AI agent connected to Reduck to run reduck/clicks.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/list_deals

### Is there a clicks.co.za API to list Clicks deals?

You do not need one. "List Clicks deals" drives the real clicks.co.za pages in a browser, so it works whether or not clicks.co.za offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, per_page.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor.

### Do I need to be logged in to clicks.co.za?

No. It only uses pages of clicks.co.za that are reachable without signing in.

### Does it change anything on clicks.co.za, or only read data?

It only reads. It looks things up on clicks.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/clicks.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/clicks.co.za/list_deals
