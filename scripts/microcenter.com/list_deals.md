# List Micro Center deals

Automatically list Micro Center deals on microcenter.com. List the products of a deals page of Micro Center (microcenter.com) at one store, 24 at a time, in the site's order. The default is Top Deals. tabs lists the deals pages of the site's menu now (Member Days Deals, and the top deals of PC parts, laptops, monitors and more), and tab reads one of them by its id. Each deal has its product id and link (Get a Micro Center product takes either), title, brand, SKU, category, picture, price, struck-through price and saving in US dollars, rating and review count, stock or shipping text, condition, and the other offers of the card, such as a member saving, a bundle or an open box price, which are never taken off the price. Micro Center also puts products with no struck-through price on these pages: their list_price is null. A product whose price shows only in the cart has a null price. Prices and stock depend on the store: pass store_id (three digits from the site's store picker, for example 081 for Fairfax, VA, or 029 for the web store, shippable items) or omit it for the store Micro Center sets for a new guest. Pass next_cursor back as cursor for the next page; it is null on the last page. A page with no deal returns an empty list, and an unknown tab is refused with the list of the ones online.

- Site: microcenter.com
- Address: `reduck/microcenter.com/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microcenter.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microcenter.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Top Deals.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `store_id` (string, optional): Micro Center store whose deals, prices and stock to show, as three digits from the site's store picker, for example 081 (Fairfax, VA) or 029 (the web store, shippable items). Omit for the store Micro Center sets for a new guest. Keep the same store from one page to the next.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages of the site's menu now, in its order.
- `deals` (array, required): The products of the page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `store_id` (string | null, optional): The store whose deals, prices and stock are shown.
- `store_name` (string | null, optional)
- `total_results` (integer | null, optional): Number of products of the deals page, as Micro Center states it. Null when it states none, as on a page with no deal.

## FAQ

### What does "List Micro Center deals" do?

List the products of a deals page of Micro Center (microcenter.com) at one store, 24 at a time, in the site's order. The default is Top Deals. tabs lists the deals pages of the site's menu now (Member Days Deals, and the top deals of PC parts, laptops, monitors and more), and tab reads one of them by its id. Each deal has its product id and link (Get a Micro Center product takes either), title, brand, SKU, category, picture, price, struck-through price and saving in US dollars, rating and review count, stock or shipping text, condition, and the other offers of the card, such as a member saving, a bundle or an open box price, which are never taken off the price. Micro Center also puts products with no struck-through price on these pages: their list_price is null. A product whose price shows only in the cart has a null price. Prices and stock depend on the store: pass store_id (three digits from the site's store picker, for example 081 for Fairfax, VA, or 029 for the web store, shippable items) or omit it for the store Micro Center sets for a new guest. Pass next_cursor back as cursor for the next page; it is null on the last page. A page with no deal returns an empty list, and an unknown tab is refused with the list of the ones online.

### How do I automatically list Micro Center deals on microcenter.com?

Ask an AI agent connected to Reduck to run reduck/microcenter.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microcenter.com/list_deals

### Is there a microcenter.com API to list Micro Center deals?

You do not need one. "List Micro Center deals" drives the real microcenter.com pages in a browser, so it works whether or not microcenter.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, store_id.

### What does it return?

It returns tab, url, tabs, deals, store_id, store_name, next_cursor, total_results.

### Do I need to be logged in to microcenter.com?

No. It only uses pages of microcenter.com that are reachable without signing in.

### Does it change anything on microcenter.com, or only read data?

It only reads. It looks things up on microcenter.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microcenter.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microcenter.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microcenter.com/list_deals
