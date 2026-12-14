# List refurbed.de deals

Automatically list refurbed.de deals on refurbed.de. List the products on a deals page of refurbed.de, the German shop of refurbished tech (for example its Christmas page). Without tab it reads the first deals page that the home page links now; tabs lists the deals pages the site links, with an id to pass back as tab. Each product has its name, URL, product and offer ids, brand, category, image, price in euros and the struck-through price the tile shows with its text as the site writes it (for refurbished items, the price of the item new, for example "1.109,60 € (Neu)"), the tile's badges (for example "Bestseller") and rating. A product the page lists without a struck-through price has list_price null. A deals page shows all its products at once, with their count in total. Deals pages change with the shop's campaigns; an unknown tab is refused with the list of the pages linked now. Texts are in German.

- Site: refurbed.de
- Address: `reduck/refurbed.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/refurbed.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/refurbed.de/list_deals
```

## Input

- `tab` (string, optional): A deals page of refurbed.de by its id from tabs (for example christmas, the path /angebote/christmas/). Omit to read the first deals page the home page links.

## Output

- `tab` (string | null, required): The id of the deals page read; null when the site links none.
- `url` (string, required): The page read.
- `tabs` (array, required): The deals pages the site links now.
- `deals` (array, required)
- `total` (integer, required): The number of products the page states it holds.
- `title` (string | null, optional): The heading of the deals page.
- `reason` (string | null, optional): Why deals is empty, when the site links no deals page.

## FAQ

### What does "List refurbed.de deals" do?

List the products on a deals page of refurbed.de, the German shop of refurbished tech (for example its Christmas page). Without tab it reads the first deals page that the home page links now; tabs lists the deals pages the site links, with an id to pass back as tab. Each product has its name, URL, product and offer ids, brand, category, image, price in euros and the struck-through price the tile shows with its text as the site writes it (for refurbished items, the price of the item new, for example "1.109,60 € (Neu)"), the tile's badges (for example "Bestseller") and rating. A product the page lists without a struck-through price has list_price null. A deals page shows all its products at once, with their count in total. Deals pages change with the shop's campaigns; an unknown tab is refused with the list of the pages linked now. Texts are in German.

### How do I automatically list refurbed.de deals on refurbed.de?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/list_deals

### Is there a refurbed.de API to list refurbed.de deals?

You do not need one. "List refurbed.de deals" drives the real refurbed.de pages in a browser, so it works whether or not refurbed.de offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, total, reason.

### Do I need to be logged in to refurbed.de?

No. It only uses pages of refurbed.de that are reachable without signing in.

### Does it change anything on refurbed.de, or only read data?

It only reads. It looks things up on refurbed.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/refurbed.de/list_deals
