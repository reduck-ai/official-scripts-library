# List Bonito deals

Automatically list Bonito deals on bonito.pl. List the products on the deals pages of bonito.pl, a Polish shop for books, toys, games and household goods: its clearance sale by default, or one of its current promotions, by the id from tabs. Returns one page of up to 24 products in page order, each with its id, URL, name, price in Polish zloty, list_price with its label as the shop writes it, picture, stock line and badges. list_price is the earlier or cover price above the price of today. The shop also lists products with no such price, a few in the sale and many in some promotions: their list_price is null, so they show no reduction. The shop's sort and price filter apply, and its category filter on the sale. tabs lists the sale and every promotion the shop shows now; promotions change often. Pass next_cursor back as cursor for the next page; it is null on the last one.

- Site: bonito.pl
- Address: `reduck/bonito.pl/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonito.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonito.pl/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs: wyprzedaz is the clearance sale, any other a promotion.
- `sort` (string, optional): The shop's sort orders. The shop's own default is popularity-desc.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `category` (integer, optional): One of the shop's categories, for the clearance sale: 1 books, 2 toys, 3 audiobooks, 4 music, 5 games, 6 puzzles, 7 stationery, 9 films, 10 mother and child, 11 electronics, 12 home and garden, 13 pets, 14 sport and tourism, 15 clothing and accessories, 16 party, 17 coffee and tea, 18 health and beauty.
- `price_max` (number, optional): Highest price, in zloty.
- `price_min` (number, optional): Lowest price, in zloty.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, optional): The products the shop counts in this place, reduced or not.

## FAQ

### What does "List Bonito deals" do?

List the products on the deals pages of bonito.pl, a Polish shop for books, toys, games and household goods: its clearance sale by default, or one of its current promotions, by the id from tabs. Returns one page of up to 24 products in page order, each with its id, URL, name, price in Polish zloty, list_price with its label as the shop writes it, picture, stock line and badges. list_price is the earlier or cover price above the price of today. The shop also lists products with no such price, a few in the sale and many in some promotions: their list_price is null, so they show no reduction. The shop's sort and price filter apply, and its category filter on the sale. tabs lists the sale and every promotion the shop shows now; promotions change often. Pass next_cursor back as cursor for the next page; it is null on the last one.

### How do I automatically list Bonito deals on bonito.pl?

Ask an AI agent connected to Reduck to run reduck/bonito.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonito.pl/list_deals

### Is there a bonito.pl API to list Bonito deals?

You do not need one. "List Bonito deals" drives the real bonito.pl pages in a browser, so it works whether or not bonito.pl offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, category, price_max, price_min.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to bonito.pl?

No. It only uses pages of bonito.pl that are reachable without signing in.

### Does it change anything on bonito.pl, or only read data?

It only reads. It looks things up on bonito.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonito.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonito.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonito.pl/list_deals
