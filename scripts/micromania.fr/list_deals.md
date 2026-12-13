# List Micromania deals

Automatically list Micromania deals on micromania.fr. List the products of a deals page of Micromania.fr (video games, consoles, trading cards and gaming goods), in the site's order, about 20 at a time. The deals pages are those of the sale in the shop's menu now (for example Offres de Noël): tabs lists them, and tab reads one of them by its id (for example games, accessories or Amiibo). The default is the page of all offers. Each deal has its id and link (Get Micromania product takes the link), title, picture, price and struck-through price before the discount in euros, discount percentage, deal label (for example Baisse de prix), rating, review count, stock line and second-hand mark. Micromania also puts products with no struck-through price on these pages: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Between two sales, when the menu has no sale, deals and tabs are empty. Texts are in French.

- Site: micromania.fr
- Address: `reduck/micromania.fr/list_deals`
- Updated: 2026-12-12 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/micromania.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/micromania.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for the page of all offers.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string | null, required): The id of the deals page read. Null when the shop has no sale now.
- `url` (string, required): The page read.
- `tabs` (array, required): The deals pages online now, in the site's order.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Micromania writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Micromania states it.

## FAQ

### What does "List Micromania deals" do?

List the products of a deals page of Micromania.fr (video games, consoles, trading cards and gaming goods), in the site's order, about 20 at a time. The deals pages are those of the sale in the shop's menu now (for example Offres de Noël): tabs lists them, and tab reads one of them by its id (for example games, accessories or Amiibo). The default is the page of all offers. Each deal has its id and link (Get Micromania product takes the link), title, picture, price and struck-through price before the discount in euros, discount percentage, deal label (for example Baisse de prix), rating, review count, stock line and second-hand mark. Micromania also puts products with no struck-through price on these pages: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Between two sales, when the menu has no sale, deals and tabs are empty. Texts are in French.

### How do I automatically list Micromania deals on micromania.fr?

Ask an AI agent connected to Reduck to run reduck/micromania.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/micromania.fr/list_deals

### Is there a micromania.fr API to list Micromania deals?

You do not need one. "List Micromania deals" drives the real micromania.fr pages in a browser, so it works whether or not micromania.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to micromania.fr?

No. It only uses pages of micromania.fr that are reachable without signing in.

### Does it change anything on micromania.fr, or only read data?

It only reads. It looks things up on micromania.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/micromania.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/micromania.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/micromania.fr/list_deals
