# List Decathlon Poland deals

Automatically list Decathlon Poland deals on decathlon.pl. List the products of a deals page of Decathlon Poland (decathlon.pl, Polish site, prices in Polish zloty), 40 at a time, in the site's order. The default is Promocje, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Okazje akcesoria, Odżywcze okazje, and the used products of Second Life by category), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Poland product takes the link), title, brand, picture, price and the price before the discount in Polish zloty, the discount, the small lines under the price (lowest price before the discount, catalogue price, price when new) and the dates of the promotion as Decathlon writes them, the coupon (what to do to pay less, such as buying several with a code), badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Polish.

- Site: decathlon.pl
- Address: `reduck/decathlon.pl/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.pl/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example produkty-second-life/rowery-second-life). Omit for Promocje, the shop's deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The page read: the site can open a tab at another address.
- `tabs` (array, required): The deals pages the site links now, the default one first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Decathlon states it.

## FAQ

### What does "List Decathlon Poland deals" do?

List the products of a deals page of Decathlon Poland (decathlon.pl, Polish site, prices in Polish zloty), 40 at a time, in the site's order. The default is Promocje, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Okazje akcesoria, Odżywcze okazje, and the used products of Second Life by category), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Poland product takes the link), title, brand, picture, price and the price before the discount in Polish zloty, the discount, the small lines under the price (lowest price before the discount, catalogue price, price when new) and the dates of the promotion as Decathlon writes them, the coupon (what to do to pay less, such as buying several with a code), badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Polish.

### How do I automatically list Decathlon Poland deals on decathlon.pl?

Ask an AI agent connected to Reduck to run reduck/decathlon.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.pl/list_deals

### Is there a decathlon.pl API to list Decathlon Poland deals?

You do not need one. "List Decathlon Poland deals" drives the real decathlon.pl pages in a browser, so it works whether or not decathlon.pl offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.pl?

No. It only uses pages of decathlon.pl that are reachable without signing in.

### Does it change anything on decathlon.pl, or only read data?

It only reads. It looks things up on decathlon.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.pl/list_deals
