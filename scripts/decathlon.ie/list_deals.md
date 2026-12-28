# List Decathlon Ireland deals

Automatically list Decathlon Ireland deals on decathlon.ie. List the products of a sale page of Decathlon Ireland (decathlon.ie, English site, prices in euros), 40 at a time, in the site's order. The default is the seasonal sale page in the shop's menu (Winter Sale now). tabs lists the sale pages the site links (for example the sales of each sport, Womens sportswear Sales, Mens Sportswear Sales, Kids Sportswear Sales, New Lower Prices), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Ireland product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so.

- Site: decathlon.ie
- Address: `reduck/decathlon.ie/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ie/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs (for example seasonal-sale/running-sales or shops/new-lower-prices). Omit for the seasonal sale page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the sale page read.
- `url` (string, required): The sale page read.
- `tabs` (array, required): The sale pages the site links now, the seasonal sale first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the sale page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the sale page, as Decathlon states it.

## FAQ

### What does "List Decathlon Ireland deals" do?

List the products of a sale page of Decathlon Ireland (decathlon.ie, English site, prices in euros), 40 at a time, in the site's order. The default is the seasonal sale page in the shop's menu (Winter Sale now). tabs lists the sale pages the site links (for example the sales of each sport, Womens sportswear Sales, Mens Sportswear Sales, Kids Sportswear Sales, New Lower Prices), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Ireland product takes the link), title, brand, picture, price and the price before the discount in euros, the discount and the dates of the promotion as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so.

### How do I automatically list Decathlon Ireland deals on decathlon.ie?

Ask an AI agent connected to Reduck to run reduck/decathlon.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/list_deals

### Is there a decathlon.ie API to list Decathlon Ireland deals?

You do not need one. "List Decathlon Ireland deals" drives the real decathlon.ie pages in a browser, so it works whether or not decathlon.ie offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.ie?

No. It only uses pages of decathlon.ie that are reachable without signing in.

### Does it change anything on decathlon.ie, or only read data?

It only reads. It looks things up on decathlon.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ie/list_deals
