# List Liquides Imaginaires deals

Automatically list Liquides Imaginaires deals on liquidesimaginaires.com. List the products Liquides Imaginaires (US store, prices in US dollars) sells below their regular price. The site has no sale page and no sale filter, so this reads its shop listing, 12 products a page, in all categories or in one category passed as tab (ids from tabs: perfumes, discovery-sets, gifting, accessories-care), and returns in deals the products of that page that show a price before a discount, each with its price, that price before the discount, size, URL and handle. deals is empty when no product of the page is reduced, which is the usual case: the house rarely discounts. Pass next_cursor back as cursor to read the next page; it is null on the last. Also returns the gift-with-purchase campaign the site runs, when one is on (its threshold and dates).

- Site: liquidesimaginaires.com
- Address: `reduck/liquidesimaginaires.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/liquidesimaginaires.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/list_deals
```

## Input

- `tab` (string, optional): A category of the shop by its id from tabs (perfumes, discovery-sets, gifting, accessories-care). Omit for all products.
- `cursor` (string, optional): next_cursor of the previous page. Omit for the first page.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (string | null, required)
- `products_on_page` (integer, required)
- `total_count` (integer | null, optional)
- `gift_campaign` (object | null, optional)

## FAQ

### What does "List Liquides Imaginaires deals" do?

List the products Liquides Imaginaires (US store, prices in US dollars) sells below their regular price. The site has no sale page and no sale filter, so this reads its shop listing, 12 products a page, in all categories or in one category passed as tab (ids from tabs: perfumes, discovery-sets, gifting, accessories-care), and returns in deals the products of that page that show a price before a discount, each with its price, that price before the discount, size, URL and handle. deals is empty when no product of the page is reduced, which is the usual case: the house rarely discounts. Pass next_cursor back as cursor to read the next page; it is null on the last. Also returns the gift-with-purchase campaign the site runs, when one is on (its threshold and dates).

### How do I automatically list Liquides Imaginaires deals on liquidesimaginaires.com?

Ask an AI agent connected to Reduck to run reduck/liquidesimaginaires.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/list_deals

### Is there a liquidesimaginaires.com API to list Liquides Imaginaires deals?

You do not need one. "List Liquides Imaginaires deals" drives the real liquidesimaginaires.com pages in a browser, so it works whether or not liquidesimaginaires.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_count, gift_campaign, products_on_page.

### Do I need to be logged in to liquidesimaginaires.com?

No. It only uses pages of liquidesimaginaires.com that are reachable without signing in.

### Does it change anything on liquidesimaginaires.com, or only read data?

It only reads. It looks things up on liquidesimaginaires.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/liquidesimaginaires.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/liquidesimaginaires.com/list_deals
