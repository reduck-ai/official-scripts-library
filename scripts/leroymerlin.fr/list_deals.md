# List Leroy Merlin deals

Automatically list Leroy Merlin deals on leroymerlin.fr. List the products of a deals page of Leroy Merlin (leroymerlin.fr), one page at a time, in the site's order. The default is Bonnes affaires, the shop's permanent deals page. tabs lists the deals pages it links to now (for example clearance, lowered prices, second-hand or the promotions of the month), and tab reads one of them by its id. Each deal has its reference and link (Get Leroy Merlin product takes the link), title, picture, price and struck-through price in euros, discount and deal labels, the dates or conditions of the price, seller, rating, review count, condition, delivery line and shipping price (0 when the card says delivery is free). Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. Fails with cause "blocked" when Leroy Merlin refuses the browser. On a managed browser, set the country to FR. Texts are in French.

- Site: leroymerlin.fr
- Address: `reduck/leroymerlin.fr/list_deals`
- Updated: 2026-12-17 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Bonnes affaires, the shop's permanent deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now: Bonnes affaires, then those it links to, in its order.
- `deals` (array, required): The products of the page, in the site's order. A sponsored product can be in it twice.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `title` (string | null, optional): The title of the deals page, as the site writes it.
- `page_count` (integer | null, optional): Null on a page with no pager.

## FAQ

### What does "List Leroy Merlin deals" do?

List the products of a deals page of Leroy Merlin (leroymerlin.fr), one page at a time, in the site's order. The default is Bonnes affaires, the shop's permanent deals page. tabs lists the deals pages it links to now (for example clearance, lowered prices, second-hand or the promotions of the month), and tab reads one of them by its id. Each deal has its reference and link (Get Leroy Merlin product takes the link), title, picture, price and struck-through price in euros, discount and deal labels, the dates or conditions of the price, seller, rating, review count, condition, delivery line and shipping price (0 when the card says delivery is free). Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. Fails with cause "blocked" when Leroy Merlin refuses the browser. On a managed browser, set the country to FR. Texts are in French.

### How do I automatically list Leroy Merlin deals on leroymerlin.fr?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.fr/list_deals

### Is there a leroymerlin.fr API to list Leroy Merlin deals?

You do not need one. "List Leroy Merlin deals" drives the real leroymerlin.fr pages in a browser, so it works whether or not leroymerlin.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, page_count, next_cursor.

### Do I need to be logged in to leroymerlin.fr?

No. It only uses pages of leroymerlin.fr that are reachable without signing in.

### Does it change anything on leroymerlin.fr, or only read data?

It only reads. It looks things up on leroymerlin.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.fr/list_deals
