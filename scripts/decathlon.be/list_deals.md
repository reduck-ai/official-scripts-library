# List Decathlon Belgium deals

Automatically list Decathlon Belgium deals on decathlon.be. List the products of a deals page of Decathlon Belgium (decathlon.be, French site, prices in euros), 40 at a time, in the site's order. The default is Promos, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Promos et bons plans femme, homme, enfant, chaussures, running, camping), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Belgium product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in French.

- Site: decathlon.be
- Address: `reduck/decathlon.be/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.be/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example deals/promos-running). Omit for Promos, the shop's deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages the site links now, Promos first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Decathlon states it.

## FAQ

### What does "List Decathlon Belgium deals" do?

List the products of a deals page of Decathlon Belgium (decathlon.be, French site, prices in euros), 40 at a time, in the site's order. The default is Promos, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Promos et bons plans femme, homme, enfant, chaussures, running, camping), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Belgium product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in French.

### How do I automatically list Decathlon Belgium deals on decathlon.be?

Ask an AI agent connected to Reduck to run reduck/decathlon.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.be/list_deals

### Is there a decathlon.be API to list Decathlon Belgium deals?

You do not need one. "List Decathlon Belgium deals" drives the real decathlon.be pages in a browser, so it works whether or not decathlon.be offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.be?

No. It only uses pages of decathlon.be that are reachable without signing in.

### Does it change anything on decathlon.be, or only read data?

It only reads. It looks things up on decathlon.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.be/list_deals
