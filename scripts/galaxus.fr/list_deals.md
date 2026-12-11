# List Galaxus France deals

Automatically list Galaxus France deals on galaxus.fr. List the products on a deals page of Galaxus France (galaxus.fr), 60 at a time: Déstockage (sale, clearance, the page the store menu links to, the default) or Promotions (promotion). Each deal has its product id, link, name, properties, brand, category, price in euros and the struck-through price before it with its type, the discount in percent, labels, rating, review count, availability, offer type and pictures. Also returns the deals pages the store links to (tabs) and the categories the page offers (categories), whose id narrows the page to one category. Pass next_cursor back as cursor for the next 60; it is null at the end of the list. A deals page with no product today returns deals empty. Texts are in French.

- Site: galaxus.fr
- Address: `reduck/galaxus.fr/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/list_deals
```

## Input

- `tab` (string, optional): The deals page: sale (Déstockage, clearance, linked from the store menu) or promotion (Promotions). The ids are those of tabs.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the start of the list.
- `category` (string, optional): A category of the deals page, by its id from categories of an earlier call (for example s1/sector/it-multimedia-1). Omit for the whole page.

## Output

- `tab` (string, required): The deals page read.
- `url` (string, required): The page opened.
- `tabs` (array, required): The deals pages of the store: the one read and those the page links to.
- `deals` (array, required): The products of the page, in its order.
- `categories` (array, required): The categories the deals page offers.
- `next_cursor` (integer | null, required): Cursor of the next 60 products; null at the end of the list.
- `category` (string | null, optional): The category the page was narrowed to.
- `total_count` (integer | null, optional): Number of products in the whole list.

## FAQ

### What does "List Galaxus France deals" do?

List the products on a deals page of Galaxus France (galaxus.fr), 60 at a time: Déstockage (sale, clearance, the page the store menu links to, the default) or Promotions (promotion). Each deal has its product id, link, name, properties, brand, category, price in euros and the struck-through price before it with its type, the discount in percent, labels, rating, review count, availability, offer type and pictures. Also returns the deals pages the store links to (tabs) and the categories the page offers (categories), whose id narrows the page to one category. Pass next_cursor back as cursor for the next 60; it is null at the end of the list. A deals page with no product today returns deals empty. Texts are in French.

### How do I automatically list Galaxus France deals on galaxus.fr?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/list_deals

### Is there a galaxus.fr API to list Galaxus France deals?

You do not need one. "List Galaxus France deals" drives the real galaxus.fr pages in a browser, so it works whether or not galaxus.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, category.

### What does it return?

It returns tab, url, tabs, deals, category, categories, next_cursor, total_count.

### Do I need to be logged in to galaxus.fr?

No. It only uses pages of galaxus.fr that are reachable without signing in.

### Does it change anything on galaxus.fr, or only read data?

It only reads. It looks things up on galaxus.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.fr/list_deals
