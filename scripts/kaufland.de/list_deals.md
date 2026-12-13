# List Kaufland deals

Automatically list Kaufland deals on kaufland.de. List the products of a deals page of Kaufland's online marketplace (kaufland.de), in the site's order, about 30 at a time. The default is Deals, the shop's permanent deals page. tabs lists the other ones online now (for example Xmas Deals, vouchers, under 50 €, used products, clearance), and tab reads one of them by its id. categories lists the categories of the page read, and category keeps one of them by its id. Each deal has its id and link (Get Kaufland product takes the link), title, picture, price in euros, struck-through or recommended retail price with what that price is, discount label, badges, rating, review count, condition, free delivery, and the voucher or quantity discount the card offers, which is never taken off the price. Kaufland also puts products with no higher price on these pages: their list_price is null. Carousels above the list of an event's page are not read. Pass next_cursor back as cursor for the next products; it is null at the end of the list, and a cursor past the end returns an empty list. An unknown tab or category is refused with the list of the ones online. Texts are in German.

- Site: kaufland.de
- Address: `reduck/kaufland.de/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kaufland.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kaufland.de/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example clearance. Omit for Deals, the shop's permanent deals page.
- `cursor` (string, optional): next_cursor of the previous call, as it is, with the same tab and category. Omit for the first products.
- `category` (string, optional): A category of the deals page, by its id from categories. Omit for all of them.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now.
- `deals` (array, required): The products of the list, in the site's order.
- `categories` (array, required): The categories of the page read.
- `next_cursor` (string | null, required): The position of the next products, as Kaufland gives it: pass it as cursor, as it is. On some pages it stays the same from one call to the next, and each call with it gives the products after the last ones read. Null at the end of the list.
- `message` (string | null, optional): What Kaufland says when the page has no deal, in its words. Null when there are deals.
- `category` (string | null, optional): The id of the category read. Null for all of them.

## FAQ

### What does "List Kaufland deals" do?

List the products of a deals page of Kaufland's online marketplace (kaufland.de), in the site's order, about 30 at a time. The default is Deals, the shop's permanent deals page. tabs lists the other ones online now (for example Xmas Deals, vouchers, under 50 €, used products, clearance), and tab reads one of them by its id. categories lists the categories of the page read, and category keeps one of them by its id. Each deal has its id and link (Get Kaufland product takes the link), title, picture, price in euros, struck-through or recommended retail price with what that price is, discount label, badges, rating, review count, condition, free delivery, and the voucher or quantity discount the card offers, which is never taken off the price. Kaufland also puts products with no higher price on these pages: their list_price is null. Carousels above the list of an event's page are not read. Pass next_cursor back as cursor for the next products; it is null at the end of the list, and a cursor past the end returns an empty list. An unknown tab or category is refused with the list of the ones online. Texts are in German.

### How do I automatically list Kaufland deals on kaufland.de?

Ask an AI agent connected to Reduck to run reduck/kaufland.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kaufland.de/list_deals

### Is there a kaufland.de API to list Kaufland deals?

You do not need one. "List Kaufland deals" drives the real kaufland.de pages in a browser, so it works whether or not kaufland.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, category.

### What does it return?

It returns tab, url, tabs, deals, message, category, categories, next_cursor.

### Do I need to be logged in to kaufland.de?

No. It only uses pages of kaufland.de that are reachable without signing in.

### Does it change anything on kaufland.de, or only read data?

It only reads. It looks things up on kaufland.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kaufland.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kaufland.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kaufland.de/list_deals
