# List bol.com deals

Automatically list bol.com deals on bol.com. List the products of a deals page of bol.com (Netherlands, Dutch site), in the site's order. The default is Alle aanbiedingen, the shop's deals page, with four products for each main category (toys, electronics, books and others). tabs lists the deals pages online now: each category with all its offers, the deal of the day when there is one, and the sale lists of the menu. Pass one of their ids as tab to read that page, about 24 to 30 products at a time. Each deal has its product id (Get bol.com product takes it), link, title, picture, price in euros, the price before the discount with what it is (Adviesprijs or Meestal), the price for Select members, the deal label (for example deal, in prijs verlaagd or 2e halve prijs), condition, availability and delivery line. The products of a tab also have their brand, seller, rating and review count. Some offers are not a lower price, such as 3 + 1 gratis: their list_price is null when bol.com shows none, and their price is the one for a single item. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past it returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in Dutch. On a cloud browser, run it with country "NL".

- Site: bol.com
- Address: `reduck/bol.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bol.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bol.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Alle aanbiedingen, the shop's deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `tabs` (array, required): The deals pages online now, Alle aanbiedingen first.
- `deals` (array, required): The products of the page, in the site's order.
- `url` (string, optional): The deals page read.
- `title` (string | null, optional): The title of the deals page, as bol.com writes it.
- `next_cursor` (integer | null, optional): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, optional): Number of products of the deals page. Null on Alle aanbiedingen, which states none.

## FAQ

### What does "List bol.com deals" do?

List the products of a deals page of bol.com (Netherlands, Dutch site), in the site's order. The default is Alle aanbiedingen, the shop's deals page, with four products for each main category (toys, electronics, books and others). tabs lists the deals pages online now: each category with all its offers, the deal of the day when there is one, and the sale lists of the menu. Pass one of their ids as tab to read that page, about 24 to 30 products at a time. Each deal has its product id (Get bol.com product takes it), link, title, picture, price in euros, the price before the discount with what it is (Adviesprijs or Meestal), the price for Select members, the deal label (for example deal, in prijs verlaagd or 2e halve prijs), condition, availability and delivery line. The products of a tab also have their brand, seller, rating and review count. Some offers are not a lower price, such as 3 + 1 gratis: their list_price is null when bol.com shows none, and their price is the one for a single item. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past it returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in Dutch. On a cloud browser, run it with country "NL".

### How do I automatically list bol.com deals on bol.com?

Ask an AI agent connected to Reduck to run reduck/bol.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/list_deals

### Is there a bol.com API to list bol.com deals?

You do not need one. "List bol.com deals" drives the real bol.com pages in a browser, so it works whether or not bol.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to bol.com?

No. It only uses pages of bol.com that are reachable without signing in.

### Does it change anything on bol.com, or only read data?

It only reads. It looks things up on bol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bol.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bol.com/list_deals
