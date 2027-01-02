# List 21RUN deals

Automatically list 21RUN deals on 21run.com. List the products that 21RUN (21run.com), the running shop, sells below their recommended price, one page of up to 32 at a time: id and URL (Get 21RUN product takes both), item number, name, brand, price, the price struck through beside it, color, badges and picture. Without tab, it reads the whole sale. tabs lists the sale pages the shop links to (women, men, shoes, clothing, accessories, price bands, and brands such as ASICS or HOKA): pass an id back as tab to read that page only. The site's sort orders and filters apply; filters gives those of the page. country picks the store that delivers to Germany (the default), Austria, France, Sweden, Denmark, Ireland, Italy, Luxembourg, Portugal or Spain, with its own prices, currency and language, and tab ids of its own. Pass next_cursor back as cursor, with the same arguments, for the next page; it is null on the last one. A page with nothing reduced, or after the last one, returns an empty list. coupon is the discount code that a page gives for all its products; a product can have a code that only its own page shows. Cards show no stock or delivery line: Get 21RUN product gives them. A tab the shop does not have is refused.

- Site: 21run.com
- Address: `reduck/21run.com/list_deals`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/21run.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/21run.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs, for example sale/damen. Omit for the whole sale.
- `sort` (string, optional): Sort order: position (recommended), first_stock_date (new), price_low_to_high, price_high_to_low.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `country` (string, optional): Country to deliver to, as a code: DE (the default), AT, FR, SE, DK, IE, IT, LU, PT or ES.
- `filters` (array, optional): Filters as id:value, from the filters of an earlier answer for the same tab and country, for example gender:Herren or size_eu:42. Values of one filter are alternatives, different filters all apply.
- `price_max` (integer, optional): Highest price, in euros, in every store.
- `price_min` (integer, optional): Lowest price, in euros, in every store.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required)
- `heading` (string | null, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List 21RUN deals" do?

List the products that 21RUN (21run.com), the running shop, sells below their recommended price, one page of up to 32 at a time: id and URL (Get 21RUN product takes both), item number, name, brand, price, the price struck through beside it, color, badges and picture. Without tab, it reads the whole sale. tabs lists the sale pages the shop links to (women, men, shoes, clothing, accessories, price bands, and brands such as ASICS or HOKA): pass an id back as tab to read that page only. The site's sort orders and filters apply; filters gives those of the page. country picks the store that delivers to Germany (the default), Austria, France, Sweden, Denmark, Ireland, Italy, Luxembourg, Portugal or Spain, with its own prices, currency and language, and tab ids of its own. Pass next_cursor back as cursor, with the same arguments, for the next page; it is null on the last one. A page with nothing reduced, or after the last one, returns an empty list. coupon is the discount code that a page gives for all its products; a product can have a code that only its own page shows. Cards show no stock or delivery line: Get 21RUN product gives them. A tab the shop does not have is refused.

### How do I automatically list 21RUN deals on 21run.com?

Ask an AI agent connected to Reduck to run reduck/21run.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/21run.com/list_deals

### Is there a 21run.com API to list 21RUN deals?

You do not need one. "List 21RUN deals" drives the real 21run.com pages in a browser, so it works whether or not 21run.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, country, filters, price_max, price_min.

### What does it return?

It returns tab, url, tabs, deals, filters, heading, currency, next_cursor, total_results.

### Do I need to be logged in to 21run.com?

No. It only uses pages of 21run.com that are reachable without signing in.

### Does it change anything on 21run.com, or only read data?

It only reads. It looks things up on 21run.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/21run.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/21run.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/21run.com/list_deals
