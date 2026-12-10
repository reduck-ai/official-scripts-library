# List ASOS sale deals

Automatically list ASOS sale deals on asos.com. List the deals of the ASOS UK store (asos.com): the women's or men's sale page, or another sale category page (such as Sale > Dresses), one page of up to 72 products at a time, in the site's order. For each product: product id, name, brand, colour, link, price now and price before the reduction in pounds, sale, outlet, selling fast and more colours flags, the site's badge, and image. Also gives the number of products of the page, the page count, and the sub-categories of the sale page with their links, to list the deals of one category. Use page to read the next products.

- Site: asos.com
- Address: `reduck/asos.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asos.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asos.com/list_deals
```

## Input

- `url` (string, optional): Link of an ASOS category page to read instead, with its cid, such as a sub-category of the sale page from categories (https://www.asos.com/women/sale/dresses/cat/?cid=5235).
- `page` (integer, optional): Page of products, from 1. Each page holds up to 72 products.
- `section` (string, optional): Which sale page to read when url is left out: the women's or the men's sale.

## Output

- `url` (string, required): Link of the page that was read.
- `page` (integer, required)
- `items` (array, required): Products of the page, in the site's order.
- `title` (string | null, required): Name of the category, as the site gives it.
- `currency` (string | null, required): Currency of the prices, as an ISO code (GBP).
- `pageCount` (integer | null, required)
- `categories` (array, required): Sub-categories the page links to, to read the deals of one category with url.
- `categoryId` (integer | null, required): ASOS category id (cid) of the page.
- `hasNextPage` (boolean, required)
- `totalResults` (integer | null, required): Number of products the category holds.

## FAQ

### What does "List ASOS sale deals" do?

List the deals of the ASOS UK store (asos.com): the women's or men's sale page, or another sale category page (such as Sale > Dresses), one page of up to 72 products at a time, in the site's order. For each product: product id, name, brand, colour, link, price now and price before the reduction in pounds, sale, outlet, selling fast and more colours flags, the site's badge, and image. Also gives the number of products of the page, the page count, and the sub-categories of the sale page with their links, to list the deals of one category. Use page to read the next products.

### How do I automatically list ASOS sale deals on asos.com?

Ask an AI agent connected to Reduck to run reduck/asos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asos.com/list_deals

### Is there a asos.com API to list ASOS sale deals?

You do not need one. "List ASOS sale deals" drives the real asos.com pages in a browser, so it works whether or not asos.com offers an API for this.

### What information do I need to provide?

Optional: url, page, section.

### What does it return?

It returns url, page, items, title, currency, pageCount, categories, categoryId, hasNextPage, totalResults.

### Do I need to be logged in to asos.com?

No. It only uses pages of asos.com that are reachable without signing in.

### Does it change anything on asos.com, or only read data?

It only reads. It looks things up on asos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asos.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asos.com/list_deals
