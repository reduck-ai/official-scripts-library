# List Decathlon UK deals

Automatically list Decathlon UK deals on decathlon.co.uk. List the products of a deals page of Decathlon UK (decathlon.co.uk, English site, prices in pounds), 40 at a time, in the site's order. The default is Sports Deals, the deals page of the shop's menu. tabs lists the deals pages the site links (for example its seasonal sale, Sale by Gender, Sale by Sport, New Lower Prices, Last Chance, and the sales of each sport), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon UK product takes the link), title, brand, picture, price and the former price before the discount in pounds, the discount and the notes beside the price as Decathlon writes them, coupon, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no former price has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so.

- Site: decathlon.co.uk
- Address: `reduck/decathlon.co.uk/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.co.uk/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example deals/new-lower-prices or deals/cycling-sale). Omit for Sports Deals.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages the site links now, Sports Deals first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Decathlon states it.

## FAQ

### What does "List Decathlon UK deals" do?

List the products of a deals page of Decathlon UK (decathlon.co.uk, English site, prices in pounds), 40 at a time, in the site's order. The default is Sports Deals, the deals page of the shop's menu. tabs lists the deals pages the site links (for example its seasonal sale, Sale by Gender, Sale by Sport, New Lower Prices, Last Chance, and the sales of each sport), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon UK product takes the link), title, brand, picture, price and the former price before the discount in pounds, the discount and the notes beside the price as Decathlon writes them, coupon, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no former price has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so.

### How do I automatically list Decathlon UK deals on decathlon.co.uk?

Ask an AI agent connected to Reduck to run reduck/decathlon.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.co.uk/list_deals

### Is there a decathlon.co.uk API to list Decathlon UK deals?

You do not need one. "List Decathlon UK deals" drives the real decathlon.co.uk pages in a browser, so it works whether or not decathlon.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.co.uk?

No. It only uses pages of decathlon.co.uk that are reachable without signing in.

### Does it change anything on decathlon.co.uk, or only read data?

It only reads. It looks things up on decathlon.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.co.uk/list_deals
