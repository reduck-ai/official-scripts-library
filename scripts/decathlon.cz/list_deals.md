# List Decathlon Czechia deals

Automatically list Decathlon Czechia deals on decathlon.cz. List the products of a deals page of Decathlon Czechia (decathlon.cz, Czech site, prices in Czech crowns), 40 at a time, in the site's order. The default is Doprodej a speciální nabídky, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Slevy pro ženy, Slevy pro muže, Slevy pro děti, Second life), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Czechia product takes the link), title, brand, picture, price and the price before the discount in Czech crowns, the discount as Decathlon writes it, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Czech.

- Site: decathlon.cz
- Address: `reduck/decathlon.cz/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.cz/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example deals/slevy-pro-zeny). Omit for Doprodej a speciální nabídky, the shop's deals page.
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

### What does "List Decathlon Czechia deals" do?

List the products of a deals page of Decathlon Czechia (decathlon.cz, Czech site, prices in Czech crowns), 40 at a time, in the site's order. The default is Doprodej a speciální nabídky, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Slevy pro ženy, Slevy pro muže, Slevy pro děti, Second life), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Czechia product takes the link), title, brand, picture, price and the price before the discount in Czech crowns, the discount as Decathlon writes it, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Czech.

### How do I automatically list Decathlon Czechia deals on decathlon.cz?

Ask an AI agent connected to Reduck to run reduck/decathlon.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.cz/list_deals

### Is there a decathlon.cz API to list Decathlon Czechia deals?

You do not need one. "List Decathlon Czechia deals" drives the real decathlon.cz pages in a browser, so it works whether or not decathlon.cz offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.cz?

No. It only uses pages of decathlon.cz that are reachable without signing in.

### Does it change anything on decathlon.cz, or only read data?

It only reads. It looks things up on decathlon.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.cz/list_deals
