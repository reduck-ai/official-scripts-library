# List LDLC deals

Automatically list LDLC deals on ldlc.com. List the products of a deals page of LDLC.com, in the site's order, 48 at a time. The default is every promotion on the products LDLC sells itself. tabs lists the deals pages online now: the promotions of each department (computers, TV and audio, phones, games) and the Coin des affaires, where LDLC sells returned and used products, and tab reads one of them by its id. Each deal has its id and link (Get LDLC product takes both), title, short description, picture, price and struck-through price before the discount in euros, stock line, condition, rating, review count, whether a marketplace seller sells it, badges, and the other offers of the card, such as a discount in the cart or a refund, which are never taken off the price. Products of the Coin des affaires have no struck-through price: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French.

- Site: ldlc.com
- Address: `reduck/ldlc.com/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ldlc.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ldlc.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for the first one: the promotions on the products LDLC sells itself.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now, in LDLC's order.
- `deals` (array, required): The products of the page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as LDLC states it.

## FAQ

### What does "List LDLC deals" do?

List the products of a deals page of LDLC.com, in the site's order, 48 at a time. The default is every promotion on the products LDLC sells itself. tabs lists the deals pages online now: the promotions of each department (computers, TV and audio, phones, games) and the Coin des affaires, where LDLC sells returned and used products, and tab reads one of them by its id. Each deal has its id and link (Get LDLC product takes both), title, short description, picture, price and struck-through price before the discount in euros, stock line, condition, rating, review count, whether a marketplace seller sells it, badges, and the other offers of the card, such as a discount in the cart or a refund, which are never taken off the price. Products of the Coin des affaires have no struck-through price: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French.

### How do I automatically list LDLC deals on ldlc.com?

Ask an AI agent connected to Reduck to run reduck/ldlc.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ldlc.com/list_deals

### Is there a ldlc.com API to list LDLC deals?

You do not need one. "List LDLC deals" drives the real ldlc.com pages in a browser, so it works whether or not ldlc.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to ldlc.com?

No. It only uses pages of ldlc.com that are reachable without signing in.

### Does it change anything on ldlc.com, or only read data?

It only reads. It looks things up on ldlc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ldlc.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ldlc.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ldlc.com/list_deals
