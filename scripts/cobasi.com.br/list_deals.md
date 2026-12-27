# List Cobasi deals

Automatically list Cobasi deals on cobasi.com.br. List the deals of Cobasi (cobasi.com.br, the Brazilian pet, home and garden shop) from its Promoções page, biggest discount first, one page of up to 20 at a time. Each deal has its id, sku and URL (Get Cobasi product takes the URL or the id), name, brand, the size the card shows first, price and struck-through price in Brazilian reais, discount, badges, picture and its other sizes with their prices. tabs lists the sales the home page announces now, which change with the site's events: pass the id of one as tab to read that sale only. A sale can also hold products with no struck-through price, such as buy more, pay less offers: their list_price is null. Optional filters (department, brand and others) by the values in refinements, and a price range. Pass next_cursor back as cursor for the next page; it is null on the last one. The site shows 50 pages of a list at most, so use the filters to see more of a long one. A place with no product returns an empty list.

- Site: cobasi.com.br
- Address: `reduck/cobasi.com.br/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cobasi.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs. promocoes is the Promoções page.
- `sort` (string, optional): Sort order: biggest discount, lowest price, highest price, newest.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `maxPrice` (number, optional): Highest price, in reais.
- `minPrice` (number, optional): Lowest price, in reais.
- `refinements` (array, optional): Filters to apply, by the value of an option in refinements, for example ["category-1/gatos"].

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `total_results` (integer | null, optional): Null on a page after the last one.

## FAQ

### What does "List Cobasi deals" do?

List the deals of Cobasi (cobasi.com.br, the Brazilian pet, home and garden shop) from its Promoções page, biggest discount first, one page of up to 20 at a time. Each deal has its id, sku and URL (Get Cobasi product takes the URL or the id), name, brand, the size the card shows first, price and struck-through price in Brazilian reais, discount, badges, picture and its other sizes with their prices. tabs lists the sales the home page announces now, which change with the site's events: pass the id of one as tab to read that sale only. A sale can also hold products with no struck-through price, such as buy more, pay less offers: their list_price is null. Optional filters (department, brand and others) by the values in refinements, and a price range. Pass next_cursor back as cursor for the next page; it is null on the last one. The site shows 50 pages of a list at most, so use the filters to see more of a long one. A place with no product returns an empty list.

### How do I automatically list Cobasi deals on cobasi.com.br?

Ask an AI agent connected to Reduck to run reduck/cobasi.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/list_deals

### Is there a cobasi.com.br API to list Cobasi deals?

You do not need one. "List Cobasi deals" drives the real cobasi.com.br pages in a browser, so it works whether or not cobasi.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, maxPrice, minPrice, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements, total_results.

### Do I need to be logged in to cobasi.com.br?

No. It only uses pages of cobasi.com.br that are reachable without signing in.

### Does it change anything on cobasi.com.br, or only read data?

It only reads. It looks things up on cobasi.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cobasi.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cobasi.com.br/list_deals
