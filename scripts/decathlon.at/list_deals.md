# List Decathlon Austria deals

Automatically list Decathlon Austria deals on decathlon.at. List the products of a sale page of Decathlon Austria (decathlon.at, German site, prices in euros), 40 at a time, in the site's order. The default is Sale, the shop's sale page in its menu. tabs lists the sale pages the site links (for example Damen SALE, Herren SALE, Kinder SALE, Marken SALE), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Austria product takes the link), title, brand, picture, price and the price before the discount in euros, the discount, the dates of the promotion and the lowest earlier price as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines when the card shows them. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in German.

- Site: decathlon.at
- Address: `reduck/decathlon.at/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.at/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.at/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs (for example sale/damen-sale). Omit for Sale, the shop's sale page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the sale page read.
- `url` (string, required): The page read: the site can open a tab at another address.
- `tabs` (array, required): The sale pages the site links now, the default one first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the sale page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the sale page, as Decathlon states it.

## FAQ

### What does "List Decathlon Austria deals" do?

List the products of a sale page of Decathlon Austria (decathlon.at, German site, prices in euros), 40 at a time, in the site's order. The default is Sale, the shop's sale page in its menu. tabs lists the sale pages the site links (for example Damen SALE, Herren SALE, Kinder SALE, Marken SALE), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Austria product takes the link), title, brand, picture, price and the price before the discount in euros, the discount, the dates of the promotion and the lowest earlier price as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines when the card shows them. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in German.

### How do I automatically list Decathlon Austria deals on decathlon.at?

Ask an AI agent connected to Reduck to run reduck/decathlon.at/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.at/list_deals

### Is there a decathlon.at API to list Decathlon Austria deals?

You do not need one. "List Decathlon Austria deals" drives the real decathlon.at pages in a browser, so it works whether or not decathlon.at offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.at?

No. It only uses pages of decathlon.at that are reachable without signing in.

### Does it change anything on decathlon.at, or only read data?

It only reads. It looks things up on decathlon.at and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.at/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.at/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.at/list_deals
