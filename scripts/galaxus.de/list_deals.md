# List Galaxus Germany deals

Automatically list Galaxus Germany deals on galaxus.de. List the products on a deals page of Galaxus Germany (galaxus.de), 60 at a time: Aktionen (promotion, the default) or Ausverkauf (sale, clearance). Each deal has its product id, link, name, properties, brand, category, price in euros and the struck-through price before it with its type, the discount in percent, labels, rating, review count, availability, offer type and pictures. Also returns the deals pages the store links to (tabs) and the categories the page offers (categories), whose id narrows the page to one category. Pass next_cursor back as cursor for the next 60; it is null at the end of the list. Texts are in German.

- Site: galaxus.de
- Address: `reduck/galaxus.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.de/list_deals
```

## Input

- `tab` (string, optional): The deals page: promotion (Aktionen, products on promotion) or sale (Ausverkauf, clearance). The ids are those of tabs.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the start of the list.
- `category` (string, optional): A category of the deals page, by its id from categories of an earlier call (for example s1/sector/it-multimedia-1). Omit for the whole page.

## Output

- `tab` (string, required): The deals page read.
- `url` (string, required): The page opened.
- `tabs` (array, required): The deals pages the store links to.
- `deals` (array, required): The products of the page, in its order.
- `categories` (array, required): The categories the deals page offers.
- `next_cursor` (integer | null, required): Cursor of the next 60 products; null at the end of the list.
- `category` (string | null, optional): The category the page was narrowed to.
- `total_count` (integer | null, optional): Number of products in the whole list.

## FAQ

### What does "List Galaxus Germany deals" do?

List the products on a deals page of Galaxus Germany (galaxus.de), 60 at a time: Aktionen (promotion, the default) or Ausverkauf (sale, clearance). Each deal has its product id, link, name, properties, brand, category, price in euros and the struck-through price before it with its type, the discount in percent, labels, rating, review count, availability, offer type and pictures. Also returns the deals pages the store links to (tabs) and the categories the page offers (categories), whose id narrows the page to one category. Pass next_cursor back as cursor for the next 60; it is null at the end of the list. Texts are in German.

### How do I automatically list Galaxus Germany deals on galaxus.de?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/list_deals

### Is there a galaxus.de API to list Galaxus Germany deals?

You do not need one. "List Galaxus Germany deals" drives the real galaxus.de pages in a browser, so it works whether or not galaxus.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, category.

### What does it return?

It returns tab, url, tabs, deals, category, categories, next_cursor, total_count.

### Do I need to be logged in to galaxus.de?

No. It only uses pages of galaxus.de that are reachable without signing in.

### Does it change anything on galaxus.de, or only read data?

It only reads. It looks things up on galaxus.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.de/list_deals
