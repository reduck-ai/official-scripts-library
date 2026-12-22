# List Fnac Belgium deals

Automatically list Fnac Belgium deals on fnac.be. List the products of a deals page of Fnac Belgium (fnac.be, French-language store), in the site's order, 20 a page. The default is Nos meilleurs bons plans, the deals page of the site's header; tabs lists the deals pages that Fnac's menu marks now (for example gaming, childcare, home, garden or DIY deals and flash sales) and the pages linked beside the page read. tab reads one of them by its id. Pass next_cursor back as cursor for the next page, null on the last page. Each deal has its id and link (Get Fnac Belgium product takes the id), title, picture, price and struck-through price in euros, the label of that price, badges, rating, review count, brand, seller and delivery line. Fnac also puts products with no struck-through price on these pages: their list_price is null. When Fnac shows a price for the holders of its card, it is in member_price, and price is the price without the card. A department page that only links to narrower deals pages, and a page that is not a deals page, are refused with the ids to pass instead. Texts are in French.

- Site: fnac.be
- Address: `reduck/fnac.be/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.be/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example nsh471695. Omit for Nos meilleurs bons plans.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): The products of the page, in the site's order, each one once.
- `title` (string | null, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required): Number of products of the list, as Fnac states it.

## FAQ

### What does "List Fnac Belgium deals" do?

List the products of a deals page of Fnac Belgium (fnac.be, French-language store), in the site's order, 20 a page. The default is Nos meilleurs bons plans, the deals page of the site's header; tabs lists the deals pages that Fnac's menu marks now (for example gaming, childcare, home, garden or DIY deals and flash sales) and the pages linked beside the page read. tab reads one of them by its id. Pass next_cursor back as cursor for the next page, null on the last page. Each deal has its id and link (Get Fnac Belgium product takes the id), title, picture, price and struck-through price in euros, the label of that price, badges, rating, review count, brand, seller and delivery line. Fnac also puts products with no struck-through price on these pages: their list_price is null. When Fnac shows a price for the holders of its card, it is in member_price, and price is the price without the card. A department page that only links to narrower deals pages, and a page that is not a deals page, are refused with the ids to pass instead. Texts are in French.

### How do I automatically list Fnac Belgium deals on fnac.be?

Ask an AI agent connected to Reduck to run reduck/fnac.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.be/list_deals

### Is there a fnac.be API to list Fnac Belgium deals?

You do not need one. "List Fnac Belgium deals" drives the real fnac.be pages in a browser, so it works whether or not fnac.be offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to fnac.be?

No. It only uses pages of fnac.be that are reachable without signing in.

### Does it change anything on fnac.be, or only read data?

It only reads. It looks things up on fnac.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.be/list_deals
