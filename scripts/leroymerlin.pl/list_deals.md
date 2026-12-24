# List Leroy Merlin Poland deals

Automatically list Leroy Merlin Poland deals on leroymerlin.pl. List the products of a deals page of Leroy Merlin Poland (leroymerlin.pl), one page at a time, in the site's order. The default is Promocje i niskie ceny, the shop's listing of promotions, with the site's own Promocja filter on: the products sold below their earlier price. tabs lists the promotion pages of the shop's Promocje menu now (for example a coupon offer, 2+1 or Christmas promotions), and tab reads one of them by its id. Each deal has its reference and link (Get Leroy Merlin Poland product takes the link), title, picture, price and struck-through price in złoty (PLN), discount and other badges, the dates or conditions of the price, seller, rating, review count, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free). Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. Texts are in Polish.

- Site: leroymerlin.pl
- Address: `reduck/leroymerlin.pl/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Promocje i niskie ceny with the Promocja filter, the shop's reduced products.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now: the reduced products of Promocje i niskie ceny, then the promotion pages of the Promocje menu, in its order.
- `deals` (array, required): The products of the page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `title` (string | null, optional): The title of the deals page, as the site writes it.
- `page_count` (integer | null, optional): Null on a page with no pager.

## FAQ

### What does "List Leroy Merlin Poland deals" do?

List the products of a deals page of Leroy Merlin Poland (leroymerlin.pl), one page at a time, in the site's order. The default is Promocje i niskie ceny, the shop's listing of promotions, with the site's own Promocja filter on: the products sold below their earlier price. tabs lists the promotion pages of the shop's Promocje menu now (for example a coupon offer, 2+1 or Christmas promotions), and tab reads one of them by its id. Each deal has its reference and link (Get Leroy Merlin Poland product takes the link), title, picture, price and struck-through price in złoty (PLN), discount and other badges, the dates or conditions of the price, seller, rating, review count, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free). Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. Texts are in Polish.

### How do I automatically list Leroy Merlin Poland deals on leroymerlin.pl?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/list_deals

### Is there a leroymerlin.pl API to list Leroy Merlin Poland deals?

You do not need one. "List Leroy Merlin Poland deals" drives the real leroymerlin.pl pages in a browser, so it works whether or not leroymerlin.pl offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, page_count, next_cursor.

### Do I need to be logged in to leroymerlin.pl?

No. It only uses pages of leroymerlin.pl that are reachable without signing in.

### Does it change anything on leroymerlin.pl, or only read data?

It only reads. It looks things up on leroymerlin.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.pl/list_deals
