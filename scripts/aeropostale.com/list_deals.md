# List Aéropostale deals

Automatically list Aéropostale deals on aeropostale.com. List the reduced products of Aéropostale (aeropostale.com, US clothing store): its Clearance section, one page of 36 at a time, with the site's sort orders. Each deal has its id, link (Get Aéropostale product takes it), name, color, price in US dollars, the price before the discount, badges, pictures, rating and review count. tabs gives the parts of the Clearance menu (women, men, tops, jeans, $9.99 + Under…): pass the id of one as tab to read that part only. Pass next_cursor back as cursor for the next page; it is null on the last page. list_price is mostly the shop's "Comp. Value": the price it asked before, or its estimate of what other shops ask; list_price_text gives the words of the card. Cards show no stock or delivery line: get-product gives both. A part with nothing on sale returns an empty list. An unknown tab fails with an error.

- Site: aeropostale.com
- Address: `reduck/aeropostale.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aeropostale.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/list_deals
```

## Input

- `tab` (string, optional): A part of the Clearance section, by its id from tabs, e.g. "women-teen-girls" or "men-teen-boys/tops". Default: all of it.
- `sort` (string, optional): The site's sort orders. Default: the site's own order.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)
- `heading` (string | null, optional)

## FAQ

### What does "List Aéropostale deals" do?

List the reduced products of Aéropostale (aeropostale.com, US clothing store): its Clearance section, one page of 36 at a time, with the site's sort orders. Each deal has its id, link (Get Aéropostale product takes it), name, color, price in US dollars, the price before the discount, badges, pictures, rating and review count. tabs gives the parts of the Clearance menu (women, men, tops, jeans, $9.99 + Under…): pass the id of one as tab to read that part only. Pass next_cursor back as cursor for the next page; it is null on the last page. list_price is mostly the shop's "Comp. Value": the price it asked before, or its estimate of what other shops ask; list_price_text gives the words of the card. Cards show no stock or delivery line: get-product gives both. A part with nothing on sale returns an empty list. An unknown tab fails with an error.

### How do I automatically list Aéropostale deals on aeropostale.com?

Ask an AI agent connected to Reduck to run reduck/aeropostale.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/list_deals

### Is there a aeropostale.com API to list Aéropostale deals?

You do not need one. "List Aéropostale deals" drives the real aeropostale.com pages in a browser, so it works whether or not aeropostale.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, heading, next_cursor, total_results.

### Do I need to be logged in to aeropostale.com?

No. It only uses pages of aeropostale.com that are reachable without signing in.

### Does it change anything on aeropostale.com, or only read data?

It only reads. It looks things up on aeropostale.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aeropostale.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aeropostale.com/list_deals
