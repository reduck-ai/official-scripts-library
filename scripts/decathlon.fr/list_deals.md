# List Decathlon deals

Automatically list Decathlon deals on decathlon.fr. List the products of a deals page of Decathlon.fr (French sports retailer and marketplace), 40 at a time, in the site's order. The default is Bons plans, the shop's permanent deals page. tabs lists the deals pages of its menu (for example men, women, shoes, electronics), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count, seller, condition, delivery lines, and a shipping price of 0 when the card says that home delivery is free. A product the page shows with no price before a discount has list_price null. Decathlon also lists products of marketplace sellers and second-hand ones: read seller and condition. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in French.

- Site: decathlon.fr
- Address: `reduck/decathlon.fr/list_deals`
- Updated: 2026-12-12 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example deals/bons-plans-homme). Omit for Bons plans, the shop's permanent deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now, Bons plans first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Decathlon states it. The site shows the first 250 pages at most.

## FAQ

### What does "List Decathlon deals" do?

List the products of a deals page of Decathlon.fr (French sports retailer and marketplace), 40 at a time, in the site's order. The default is Bons plans, the shop's permanent deals page. tabs lists the deals pages of its menu (for example men, women, shoes, electronics), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count, seller, condition, delivery lines, and a shipping price of 0 when the card says that home delivery is free. A product the page shows with no price before a discount has list_price null. Decathlon also lists products of marketplace sellers and second-hand ones: read seller and condition. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in French.

### How do I automatically list Decathlon deals on decathlon.fr?

Ask an AI agent connected to Reduck to run reduck/decathlon.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.fr/list_deals

### Is there a decathlon.fr API to list Decathlon deals?

You do not need one. "List Decathlon deals" drives the real decathlon.fr pages in a browser, so it works whether or not decathlon.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.fr?

No. It only uses pages of decathlon.fr that are reachable without signing in.

### Does it change anything on decathlon.fr, or only read data?

It only reads. It looks things up on decathlon.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.fr/list_deals
