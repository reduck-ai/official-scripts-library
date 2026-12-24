# List Leroy Merlin Italy deals

Automatically list Leroy Merlin Italy deals on leroymerlin.it. List the products of a deals page of Leroy Merlin Italy (leroymerlin.it), one page at a time, in the site's order. The default is Offerte, the shop's main deals page in its menu. tabs lists the deals pages it links to now (for example the season's sale, Fuori tutto, I nostri Prezzi+Bassi or last-chance items), and tab reads one of them by its id. Each deal has its reference and link (Get Leroy Merlin Italy product takes the link), title, picture, price and struck-through price in euros, discount and other badges, the dates or conditions of the price, seller, rating, review count, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free). Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. Texts are in Italian.

- Site: leroymerlin.it
- Address: `reduck/leroymerlin.it/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Offerte, the shop's main deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now: Offerte, then those it links to, in its order.
- `deals` (array, required): The products of the page, in the site's order. A sponsored product can be in it twice.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `title` (string | null, optional): The title of the deals page, as the site writes it.
- `page_count` (integer | null, optional): Null on a page with no pager.

## FAQ

### What does "List Leroy Merlin Italy deals" do?

List the products of a deals page of Leroy Merlin Italy (leroymerlin.it), one page at a time, in the site's order. The default is Offerte, the shop's main deals page in its menu. tabs lists the deals pages it links to now (for example the season's sale, Fuori tutto, I nostri Prezzi+Bassi or last-chance items), and tab reads one of them by its id. Each deal has its reference and link (Get Leroy Merlin Italy product takes the link), title, picture, price and struck-through price in euros, discount and other badges, the dates or conditions of the price, seller, rating, review count, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free). Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online. Texts are in Italian.

### How do I automatically list Leroy Merlin Italy deals on leroymerlin.it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/list_deals

### Is there a leroymerlin.it API to list Leroy Merlin Italy deals?

You do not need one. "List Leroy Merlin Italy deals" drives the real leroymerlin.it pages in a browser, so it works whether or not leroymerlin.it offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, page_count, next_cursor.

### Do I need to be logged in to leroymerlin.it?

No. It only uses pages of leroymerlin.it that are reachable without signing in.

### Does it change anything on leroymerlin.it, or only read data?

It only reads. It looks things up on leroymerlin.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.it/list_deals
