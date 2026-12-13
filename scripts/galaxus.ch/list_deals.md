# List Galaxus Switzerland deals

Automatically list Galaxus Switzerland deals on galaxus.ch. List the products on a deals page of Galaxus Switzerland (galaxus.ch), 60 at a time: Sale (promotion, the default), Clearance (sale), or one of the promotions and clearance collections those pages link to (for example "At least 50% off"). Each deal has its product id, link, name, properties, brand, category, price in Swiss francs (CHF) and the struck-through price before it with its type, the discount in percent, how many pieces are on sale and how many are sold, labels, rating, review count, availability icon, offer type and pictures. Also returns the deals pages that the page links to (tabs) and the categories it offers (categories), whose id narrows Sale or Clearance to one category. Pass next_cursor back as cursor for the next 60; it is null at the end of the list. A card gives no delivery line, shipping price or stock line in words: Get Galaxus Switzerland product gives them. An unknown tab or category is refused. Texts are in English.

- Site: galaxus.ch
- Address: `reduck/galaxus.ch/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.ch/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.ch/list_deals
```

## Input

- `tab` (string, optional): The deals page: promotion (Sale), sale (Clearance), or another id from tabs of an earlier call (for example sale/reduced-1).
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the start of the list.
- `category` (string, optional): A category of promotion or sale, by its id from categories of an earlier call (for example s1/sector/it-multimedia-1). Omit for the whole page.

## Output

- `tab` (string, required): The deals page read.
- `url` (string, required)
- `tabs` (array, required): The deals pages that the page read links to, itself included.
- `deals` (array, required): The products of the page, in its order.
- `title` (string | null, required): The title of the page.
- `categories` (array, required): The categories that the page offers.
- `next_cursor` (integer | null, required): Cursor of the next 60 products; null at the end of the list.
- `total_count` (integer | null, required): Number of products in the whole list.
- `category` (string | null, optional): The category the page was narrowed to.

## FAQ

### What does "List Galaxus Switzerland deals" do?

List the products on a deals page of Galaxus Switzerland (galaxus.ch), 60 at a time: Sale (promotion, the default), Clearance (sale), or one of the promotions and clearance collections those pages link to (for example "At least 50% off"). Each deal has its product id, link, name, properties, brand, category, price in Swiss francs (CHF) and the struck-through price before it with its type, the discount in percent, how many pieces are on sale and how many are sold, labels, rating, review count, availability icon, offer type and pictures. Also returns the deals pages that the page links to (tabs) and the categories it offers (categories), whose id narrows Sale or Clearance to one category. Pass next_cursor back as cursor for the next 60; it is null at the end of the list. A card gives no delivery line, shipping price or stock line in words: Get Galaxus Switzerland product gives them. An unknown tab or category is refused. Texts are in English.

### How do I automatically list Galaxus Switzerland deals on galaxus.ch?

Ask an AI agent connected to Reduck to run reduck/galaxus.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.ch/list_deals

### Is there a galaxus.ch API to list Galaxus Switzerland deals?

You do not need one. "List Galaxus Switzerland deals" drives the real galaxus.ch pages in a browser, so it works whether or not galaxus.ch offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, category.

### What does it return?

It returns tab, url, tabs, deals, title, category, categories, next_cursor, total_count.

### Do I need to be logged in to galaxus.ch?

No. It only uses pages of galaxus.ch that are reachable without signing in.

### Does it change anything on galaxus.ch, or only read data?

It only reads. It looks things up on galaxus.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.ch/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.ch/list_deals
