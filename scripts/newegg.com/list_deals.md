# List Newegg deals

Automatically list Newegg deals on newegg.com. List the products of a deals page of Newegg (newegg.com), in the site's order. The default is Newegg Deals, the page of all the deals. tabs lists the deals pages and categories that the page links to now (for example Shell Shocker, Clearance, Email Deals, Coupons, or the deals on memory), and tab reads one of them by its id. Each deal has its item number and link (Get Newegg product takes both), title, picture, price and struck-through price before the discount in US dollars, delivery cost, condition (Refurbished, Open Box), seller, rating and review count, and the offer line of its card, such as a promo code, which is never taken off the price. Newegg also puts products with no struck-through price on these pages: their list_price is null. A price that Newegg shows only in the cart is null. Pass next_cursor back as cursor for the next page; it is null on the last page. A tab that Newegg does not have is refused.

- Site: newegg.com
- Address: `reduck/newegg.com/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/newegg.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/newegg.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example Shell-Shocker/EventSaleStore/ID-10381). Omit for Newegg Deals, the page of all the deals.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages and categories that this page links to now, in its order.
- `deals` (array, required): The products of the page, in the site's order, sponsored ones included and flagged.
- `title` (string | null, required): The title of the deals page, as Newegg writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Newegg states it.

## FAQ

### What does "List Newegg deals" do?

List the products of a deals page of Newegg (newegg.com), in the site's order. The default is Newegg Deals, the page of all the deals. tabs lists the deals pages and categories that the page links to now (for example Shell Shocker, Clearance, Email Deals, Coupons, or the deals on memory), and tab reads one of them by its id. Each deal has its item number and link (Get Newegg product takes both), title, picture, price and struck-through price before the discount in US dollars, delivery cost, condition (Refurbished, Open Box), seller, rating and review count, and the offer line of its card, such as a promo code, which is never taken off the price. Newegg also puts products with no struck-through price on these pages: their list_price is null. A price that Newegg shows only in the cart is null. Pass next_cursor back as cursor for the next page; it is null on the last page. A tab that Newegg does not have is refused.

### How do I automatically list Newegg deals on newegg.com?

Ask an AI agent connected to Reduck to run reduck/newegg.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/newegg.com/list_deals

### Is there a newegg.com API to list Newegg deals?

You do not need one. "List Newegg deals" drives the real newegg.com pages in a browser, so it works whether or not newegg.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to newegg.com?

No. It only uses pages of newegg.com that are reachable without signing in.

### Does it change anything on newegg.com, or only read data?

It only reads. It looks things up on newegg.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/newegg.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/newegg.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/newegg.com/list_deals
