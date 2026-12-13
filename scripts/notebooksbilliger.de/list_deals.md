# List notebooksbilliger.de deals

Automatically list notebooksbilliger.de deals on notebooksbilliger.de. List the products of a deals page of notebooksbilliger.de, 20 at a time, in the site's order. The default is Restposten, the shop's permanent clearance page. tabs lists the deals pages online now (for example a seasonal sale, or the outlet with its B-stock and used products), and tab reads one of them by its id. Each deal has its id and link, title, pictures, brand, price and recommended price (UVP) in euros, discount, deal label, voucher code, stock line, delivery line, condition, rating and review count. The price is the one to pay without a voucher. The site also puts products with no recommended price on these pages: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in German.

- Site: notebooksbilliger.de
- Address: `reduck/notebooksbilliger.de/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/notebooksbilliger.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/notebooksbilliger.de/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Restposten, the shop's permanent clearance page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now.
- `deals` (array, required): The products of the page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, optional): Number of products of the deals page, as the site states it.

## FAQ

### What does "List notebooksbilliger.de deals" do?

List the products of a deals page of notebooksbilliger.de, 20 at a time, in the site's order. The default is Restposten, the shop's permanent clearance page. tabs lists the deals pages online now (for example a seasonal sale, or the outlet with its B-stock and used products), and tab reads one of them by its id. Each deal has its id and link, title, pictures, brand, price and recommended price (UVP) in euros, discount, deal label, voucher code, stock line, delivery line, condition, rating and review count. The price is the one to pay without a voucher. The site also puts products with no recommended price on these pages: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in German.

### How do I automatically list notebooksbilliger.de deals on notebooksbilliger.de?

Ask an AI agent connected to Reduck to run reduck/notebooksbilliger.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notebooksbilliger.de/list_deals

### Is there a notebooksbilliger.de API to list notebooksbilliger.de deals?

You do not need one. "List notebooksbilliger.de deals" drives the real notebooksbilliger.de pages in a browser, so it works whether or not notebooksbilliger.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to notebooksbilliger.de?

No. It only uses pages of notebooksbilliger.de that are reachable without signing in.

### Does it change anything on notebooksbilliger.de, or only read data?

It only reads. It looks things up on notebooksbilliger.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/notebooksbilliger.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notebooksbilliger.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/notebooksbilliger.de/list_deals
