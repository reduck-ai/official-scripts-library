# List ASOS sale deals

Automatically list ASOS sale deals on asos.com. List the deals of the ASOS UK store (asos.com): the women's or men's sale, or one sale page by its id from tabs (such as Dresses or Sale under £10), up to 72 products at a time, in the site's order. For each deal: product id, title, brand, colour, link, image, price and struck-through price before the reduction in pounds, discount badge, promo code price and stock line. Also gives the number of products and the sale pages online now. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

- Site: asos.com
- Address: `reduck/asos.com/list_deals`
- Updated: 2026-12-12 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asos.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asos.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs (for example 5235, the women's sale dresses). Omit for the whole sale of section.
- `url` (string, optional): Link of an ASOS category page to read instead, with its cid, such as a sub-category of the sale page from categories (https://www.asos.com/women/sale/dresses/cat/?cid=5235). Ignored when tab is given.
- `page` (integer, optional): Page of products, from 1. Each page holds up to 72 products. Used when cursor is 0.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `section` (string, optional): Which sale page to read when tab and url are left out: the women's or the men's sale.

## Output

- `url` (string, required): Link of the page that was read.
- `page` (integer, required)
- `tabs` (array, required): The sale pages online now, women's and men's, from the site's menu, then the sub-categories of the page read.
- `deals` (array, required): The products of the page, in the site's order.
- `items` (array, required): The same products as deals, under the earlier field names.
- `title` (string | null, required): Name of the category, as the site gives it.
- `currency` (string | null, required): Currency of the prices, as an ISO code (GBP).
- `pageCount` (integer | null, required)
- `categories` (array, required): Sub-categories the page links to, to read the deals of one category with url.
- `categoryId` (integer | null, required): ASOS category id (cid) of the page.
- `hasNextPage` (boolean, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `totalResults` (integer | null, required): Number of products the category holds.

## FAQ

### What does "List ASOS sale deals" do?

List the deals of the ASOS UK store (asos.com): the women's or men's sale, or one sale page by its id from tabs (such as Dresses or Sale under £10), up to 72 products at a time, in the site's order. For each deal: product id, title, brand, colour, link, image, price and struck-through price before the reduction in pounds, discount badge, promo code price and stock line. Also gives the number of products and the sale pages online now. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

### How do I automatically list ASOS sale deals on asos.com?

Ask an AI agent connected to Reduck to run reduck/asos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asos.com/list_deals

### Is there a asos.com API to list ASOS sale deals?

You do not need one. "List ASOS sale deals" drives the real asos.com pages in a browser, so it works whether or not asos.com offers an API for this.

### What information do I need to provide?

Optional: tab, url, page, cursor, section.

### What does it return?

It returns url, page, tabs, deals, items, title, currency, pageCount, categories, categoryId, hasNextPage, next_cursor, totalResults.

### Do I need to be logged in to asos.com?

No. It only uses pages of asos.com that are reachable without signing in.

### Does it change anything on asos.com, or only read data?

It only reads. It looks things up on asos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asos.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asos.com/list_deals
