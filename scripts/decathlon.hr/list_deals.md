# List Decathlon Croatia deals

Automatically list Decathlon Croatia deals on decathlon.hr. List the products of a deals page of Decathlon Croatia (decathlon.hr, Croatian site, prices in euros), 24 at a time, in the site's order. The default is Akcije, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Muškarci - akcije, Žene - akcije, Fitness, Akcije od 50%), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Croatia product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count and seller. A product the page shows with no price before a discount has list_price null. The cards show no stock or delivery line. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Croatian.

- Site: decathlon.hr
- Address: `reduck/decathlon.hr/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.hr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example 8496-muskarci-akcije). Omit for Akcije, the shop's deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required)
- `tabs` (array, required): The deals pages the site links now, the default one first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Decathlon states it. Null past the last page.

## FAQ

### What does "List Decathlon Croatia deals" do?

List the products of a deals page of Decathlon Croatia (decathlon.hr, Croatian site, prices in euros), 24 at a time, in the site's order. The default is Akcije, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Muškarci - akcije, Žene - akcije, Fitness, Akcije od 50%), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Croatia product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count and seller. A product the page shows with no price before a discount has list_price null. The cards show no stock or delivery line. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Croatian.

### How do I automatically list Decathlon Croatia deals on decathlon.hr?

Ask an AI agent connected to Reduck to run reduck/decathlon.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/list_deals

### Is there a decathlon.hr API to list Decathlon Croatia deals?

You do not need one. "List Decathlon Croatia deals" drives the real decathlon.hr pages in a browser, so it works whether or not decathlon.hr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.hr?

No. It only uses pages of decathlon.hr that are reachable without signing in.

### Does it change anything on decathlon.hr, or only read data?

It only reads. It looks things up on decathlon.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.hr/list_deals
