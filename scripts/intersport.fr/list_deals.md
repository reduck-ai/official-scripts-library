# List Intersport deals

Automatically list Intersport deals on intersport.fr. List the products of intersport.fr's deals pages (Bons plans), one page at a time: each product's code, link, brand, name, price, crossed-out price, rating and review count, as the deals page shows them. Without tab it reads all the deals; tabs gives the deals pages linked from the page read (Lifestyle, Marques, Sports, Dernières chances, Ventes Flash, and their sections), to pass back as tab. A tab with no deal today returns an empty list.

- Site: intersport.fr
- Address: `reduck/intersport.fr/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intersport.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intersport.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (e.g. "sports", "ventes-flash", "mode/homme"). Default: all the deals.
- `page` (integer, optional): Results page, about 37 products per page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages linked from this one (the first level from the main deals page, the sections of a deals page from it). Pass an id back as tab.
- `deals` (array, required)
- `title` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The product count the deals page shows.

## FAQ

### What does "List Intersport deals" do?

List the products of intersport.fr's deals pages (Bons plans), one page at a time: each product's code, link, brand, name, price, crossed-out price, rating and review count, as the deals page shows them. Without tab it reads all the deals; tabs gives the deals pages linked from the page read (Lifestyle, Marques, Sports, Dernières chances, Ventes Flash, and their sections), to pass back as tab. A tab with no deal today returns an empty list.

### How do I automatically list Intersport deals on intersport.fr?

Ask an AI agent connected to Reduck to run reduck/intersport.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.fr/list_deals

### Is there a intersport.fr API to list Intersport deals?

You do not need one. "List Intersport deals" drives the real intersport.fr pages in a browser, so it works whether or not intersport.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to intersport.fr?

No. It only uses pages of intersport.fr that are reachable without signing in.

### Does it change anything on intersport.fr, or only read data?

It only reads. It looks things up on intersport.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intersport.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intersport.fr/list_deals
