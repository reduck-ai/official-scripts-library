# List boohoo sale deals

Automatically list boohoo sale deals on boohoo.com. List the deals of boohoo.com: the whole sale, or one sale page by its id from tabs (such as Sale Dresses or £10 & Under), up to 80 products at a time, in the site's order or sorted. For each deal: id, name, brand, link, price, struck-through price before the reduction, discount, promo code offer, picture, colours, sizes in stock and badges. A product that a sale page shows with no reduction is left out. Also gives the number of products and the sale pages online now. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. country picks the store of that country, with its own sale, prices and currency.

- Site: boohoo.com
- Address: `reduck/boohoo.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boohoo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boohoo.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs (for example womens-sale-dresses). Omit for the whole sale.
- `sort` (string, optional): Sort order of the site.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `country` (string, optional): Country to shop in, as a two-letter code (US, IE, FR, DE), as the site's country picker sets it. Without it, the UK store.
- `filters` (array, optional): Filters to apply, each the filter value of a facet of an earlier call (for example sizes:10).
- `maxPrice` (number, optional): Highest price, in the currency of the store.
- `minPrice` (number, optional): Lowest price, in the currency of the store.

## Output

- `url` (string, required)
- `tabs` (array, required): The sale pages online now, from the site's menu.
- `deals` (array, required)
- `facets` (array, required): The filters the site offers for this page.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `tab` (string, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional): The products of the sale page. Null past its last page.

## FAQ

### What does "List boohoo sale deals" do?

List the deals of boohoo.com: the whole sale, or one sale page by its id from tabs (such as Sale Dresses or £10 & Under), up to 80 products at a time, in the site's order or sorted. For each deal: id, name, brand, link, price, struck-through price before the reduction, discount, promo code offer, picture, colours, sizes in stock and badges. A product that a sale page shows with no reduction is left out. Also gives the number of products and the sale pages online now. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. country picks the store of that country, with its own sale, prices and currency.

### How do I automatically list boohoo sale deals on boohoo.com?

Ask an AI agent connected to Reduck to run reduck/boohoo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boohoo.com/list_deals

### Is there a boohoo.com API to list boohoo sale deals?

You do not need one. "List boohoo sale deals" drives the real boohoo.com pages in a browser, so it works whether or not boohoo.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, country, filters, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, title, facets, currency, next_cursor, total_results.

### Do I need to be logged in to boohoo.com?

No. It only uses pages of boohoo.com that are reachable without signing in.

### Does it change anything on boohoo.com, or only read data?

It only reads. It looks things up on boohoo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boohoo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boohoo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boohoo.com/list_deals
