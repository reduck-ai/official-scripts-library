# List CarParts.com deals

Automatically list CarParts.com deals on carparts.com. List the products of a sale on CarParts.com's deals page, one page of 20 at a time: name, link, price, price before the discount, the saving as the site writes it, picture, stock, delivery, rating. It reads the first sale of the deals page unless tab names another one. tabs gives the sales the page links to now, each with its name and id; they change with the seasons. A sale can list products with no struck-through price: their list_price and discount_label are null. Pass next_cursor back as cursor for the next page; it is null on the last one. zipCode is a US ZIP code that delivery is read for.

- Site: carparts.com
- Address: `reduck/carparts.com/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carparts.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carparts.com/list_deals
```

## Input

- `tab` (string, optional): A sale of the deals page, by its id from tabs, for example last_chance_deals. Omit for the first one.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `zipCode` (string, optional): A five-digit US ZIP code: delivery is read for that place.

## Output

- `tab` (string | null, required): The id of the sale read. Null when the deals page links to no sale.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required): The number the store gives, 10,000 at most.

## FAQ

### What does "List CarParts.com deals" do?

List the products of a sale on CarParts.com's deals page, one page of 20 at a time: name, link, price, price before the discount, the saving as the site writes it, picture, stock, delivery, rating. It reads the first sale of the deals page unless tab names another one. tabs gives the sales the page links to now, each with its name and id; they change with the seasons. A sale can list products with no struck-through price: their list_price and discount_label are null. Pass next_cursor back as cursor for the next page; it is null on the last one. zipCode is a US ZIP code that delivery is read for.

### How do I automatically list CarParts.com deals on carparts.com?

Ask an AI agent connected to Reduck to run reduck/carparts.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carparts.com/list_deals

### Is there a carparts.com API to list CarParts.com deals?

You do not need one. "List CarParts.com deals" drives the real carparts.com pages in a browser, so it works whether or not carparts.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, zipCode.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to carparts.com?

No. It only uses pages of carparts.com that are reachable without signing in.

### Does it change anything on carparts.com, or only read data?

It only reads. It looks things up on carparts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carparts.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carparts.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carparts.com/list_deals
