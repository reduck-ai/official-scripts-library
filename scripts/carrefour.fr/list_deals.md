# List Carrefour deals

Automatically list Carrefour deals on carrefour.fr. List the products of Carrefour.fr's Promotions page, one page of 30 at a time, in the site's order and as a visitor who chose no store sees them. tabs lists the sections of the page: all promotions (the default), the loyalty card's advantages, each kind of promotion (for example immediate discounts), each sales operation (for example flash sales) and each department; pass an id back as tab to read that section only. Each deal has its barcode number (Get Carrefour product takes it), link, name, pictures, brand, price and struck-through price in euros, unit price, promotion badge with its end date, rating, review count, seller, availability and delivery tag. price is always the price of one item. Many promotions do not lower it: a discount from the second item, a credit on the loyalty card, or a product only shown in the paper catalogue; list_price is then null and deal_label says what the promotion is. Sponsored cards are not returned. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. The sections change with the shop's promotions: an unknown tab is refused with the list of the ones online. When Carrefour refuses this browser, the run fails with cause "blocked": run it again on another browser. Texts are in French.

- Site: carrefour.fr
- Address: `reduck/carrefour.fr/list_deals`
- Updated: 2026-12-18 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/list_deals
```

## Input

- `tab` (string, optional): A section of the Promotions page, by its id from tabs. Omit for all promotions.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the section read.
- `url` (string, required): The page read.
- `tabs` (array, required): The sections of the Promotions page now, in its order. Its coupons need an account, so they are not in the list.
- `deals` (array, required): The products of the section, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): The number of products of the section, as Carrefour gives it.

## FAQ

### What does "List Carrefour deals" do?

List the products of Carrefour.fr's Promotions page, one page of 30 at a time, in the site's order and as a visitor who chose no store sees them. tabs lists the sections of the page: all promotions (the default), the loyalty card's advantages, each kind of promotion (for example immediate discounts), each sales operation (for example flash sales) and each department; pass an id back as tab to read that section only. Each deal has its barcode number (Get Carrefour product takes it), link, name, pictures, brand, price and struck-through price in euros, unit price, promotion badge with its end date, rating, review count, seller, availability and delivery tag. price is always the price of one item. Many promotions do not lower it: a discount from the second item, a credit on the loyalty card, or a product only shown in the paper catalogue; list_price is then null and deal_label says what the promotion is. Sponsored cards are not returned. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. The sections change with the shop's promotions: an unknown tab is refused with the list of the ones online. When Carrefour refuses this browser, the run fails with cause "blocked": run it again on another browser. Texts are in French.

### How do I automatically list Carrefour deals on carrefour.fr?

Ask an AI agent connected to Reduck to run reduck/carrefour.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/list_deals

### Is there a carrefour.fr API to list Carrefour deals?

You do not need one. "List Carrefour deals" drives the real carrefour.fr pages in a browser, so it works whether or not carrefour.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to carrefour.fr?

No. It only uses pages of carrefour.fr that are reachable without signing in.

### Does it change anything on carrefour.fr, or only read data?

It only reads. It looks things up on carrefour.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.fr/list_deals
