# List E.Leclerc deals

Automatically list E.Leclerc deals on e.leclerc. List the products of e.leclerc's deals (Bonnes affaires), 40 a page: barcode number, name, brand, link, picture, the price and the struck price the card shows, the seller, and the rating and review count. Without tab, it reads "Les offres du moment", the deals of all departments. tabs lists the deals pages of Bonnes affaires (seasonal promotions, a brand's offer, a department's offers) with their id: pass one back as tab to read that page only. A product without a reduction of its own can appear on a deals page; its list_price is then null. A card shows no delivery, stock or condition: get-product gives them.

- Site: e.leclerc
- Address: `reduck/e.leclerc/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/e.leclerc/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/e.leclerc/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, e.g. "cat/les-offres-du-moment-marketplace". Omit to read "Les offres du moment".
- `page` (integer, optional): Page of the deals page, 40 products a page.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages that Bonnes affaires links to, in its order.
- `deals` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List E.Leclerc deals" do?

List the products of e.leclerc's deals (Bonnes affaires), 40 a page: barcode number, name, brand, link, picture, the price and the struck price the card shows, the seller, and the rating and review count. Without tab, it reads "Les offres du moment", the deals of all departments. tabs lists the deals pages of Bonnes affaires (seasonal promotions, a brand's offer, a department's offers) with their id: pass one back as tab to read that page only. A product without a reduction of its own can appear on a deals page; its list_price is then null. A card shows no delivery, stock or condition: get-product gives them.

### How do I automatically list E.Leclerc deals on e.leclerc?

Ask an AI agent connected to Reduck to run reduck/e.leclerc/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/e.leclerc/list_deals

### Is there a e.leclerc API to list E.Leclerc deals?

You do not need one. "List E.Leclerc deals" drives the real e.leclerc pages in a browser, so it works whether or not e.leclerc offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page.

### Do I need to be logged in to e.leclerc?

No. It only uses pages of e.leclerc that are reachable without signing in.

### Does it change anything on e.leclerc, or only read data?

It only reads. It looks things up on e.leclerc and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/e.leclerc/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/e.leclerc/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/e.leclerc/list_deals
