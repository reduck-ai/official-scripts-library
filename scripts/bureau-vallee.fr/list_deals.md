# List Bureau Vallée deals

Automatically list Bureau Vallée deals on bureau-vallee.fr. List the products of a deals page of Bureau Vallée France (bureau-vallee.fr), in the site's order, one page at a time. tabs gives the deals pages the shop has now: the discounts of its menu, the price cuts of its home page, then Bons plans and Soldes, which the shop fills at each sale and which are empty between two sales. Pass the id of one as tab to read it; without it, the first one is read. For each product: reference, link, name, price in euros with taxes, struck-through price, recommended price, the volume price or promotion to claim (coupon), badges (for example Promotion and -50%), picture, rating, review count and delivery line. A deals page can hold products with no price before the discount: their list_price and recommended_price are null. Pass next_cursor back as cursor for the next page; it is null on the last one. An unknown tab is refused with the list of the current ones. Texts are in French.

- Site: bureau-vallee.fr
- Address: `reduck/bureau-vallee.fr/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bureau-vallee.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example soldes. Omit for the first one.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The heading of the page. Between two sales, the page says there that the next one is to come.
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Bureau Vallée deals" do?

List the products of a deals page of Bureau Vallée France (bureau-vallee.fr), in the site's order, one page at a time. tabs gives the deals pages the shop has now: the discounts of its menu, the price cuts of its home page, then Bons plans and Soldes, which the shop fills at each sale and which are empty between two sales. Pass the id of one as tab to read it; without it, the first one is read. For each product: reference, link, name, price in euros with taxes, struck-through price, recommended price, the volume price or promotion to claim (coupon), badges (for example Promotion and -50%), picture, rating, review count and delivery line. A deals page can hold products with no price before the discount: their list_price and recommended_price are null. Pass next_cursor back as cursor for the next page; it is null on the last one. An unknown tab is refused with the list of the current ones. Texts are in French.

### How do I automatically list Bureau Vallée deals on bureau-vallee.fr?

Ask an AI agent connected to Reduck to run reduck/bureau-vallee.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/list_deals

### Is there a bureau-vallee.fr API to list Bureau Vallée deals?

You do not need one. "List Bureau Vallée deals" drives the real bureau-vallee.fr pages in a browser, so it works whether or not bureau-vallee.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, currency, next_cursor, total_results.

### Do I need to be logged in to bureau-vallee.fr?

No. It only uses pages of bureau-vallee.fr that are reachable without signing in.

### Does it change anything on bureau-vallee.fr, or only read data?

It only reads. It looks things up on bureau-vallee.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bureau-vallee.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bureau-vallee.fr/list_deals
