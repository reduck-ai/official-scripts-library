# List Darty deals

Automatically list Darty deals on darty.com. List the products of a deals page of Darty (darty.com), in the site's order. The default is Bons plans, the shop's permanent deals page, read whole, with the carousel (section) each product is in. tabs lists the deals pages it links to now (for example washing machine, iPhone or television deals), and tab reads one of them by its id, 30 products at a time. Each deal has its id and link (Get Darty product takes the id), title, picture, price and struck-through price before the discount in euros with what that price is, discount percentage, deal label (Bon plan, Offre Darty), rating and review count. The products of a tab also have their seller, condition, delivery lines, free delivery and other offers, such as a refund, which is never taken off the price. Darty also puts products with no struck-through price on these pages: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French.

- Site: darty.com
- Address: `reduck/darty.com/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/darty.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/darty.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Bons plans, the shop's permanent deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now: Bons plans, then those it links to, in its order.
- `deals` (array, required): The products of the page, in the site's order. A product can be in several carousels.
- `title` (string | null, required): The title of the deals page, as Darty writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Darty states it. Null on a page of carousels, which states none.

## FAQ

### What does "List Darty deals" do?

List the products of a deals page of Darty (darty.com), in the site's order. The default is Bons plans, the shop's permanent deals page, read whole, with the carousel (section) each product is in. tabs lists the deals pages it links to now (for example washing machine, iPhone or television deals), and tab reads one of them by its id, 30 products at a time. Each deal has its id and link (Get Darty product takes the id), title, picture, price and struck-through price before the discount in euros with what that price is, discount percentage, deal label (Bon plan, Offre Darty), rating and review count. The products of a tab also have their seller, condition, delivery lines, free delivery and other offers, such as a refund, which is never taken off the price. Darty also puts products with no struck-through price on these pages: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French.

### How do I automatically list Darty deals on darty.com?

Ask an AI agent connected to Reduck to run reduck/darty.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/list_deals

### Is there a darty.com API to list Darty deals?

You do not need one. "List Darty deals" drives the real darty.com pages in a browser, so it works whether or not darty.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to darty.com?

No. It only uses pages of darty.com that are reachable without signing in.

### Does it change anything on darty.com, or only read data?

It only reads. It looks things up on darty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/darty.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/darty.com/list_deals
