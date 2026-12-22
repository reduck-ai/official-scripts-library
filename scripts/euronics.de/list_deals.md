# List Euronics Germany deals

Automatically list Euronics Germany deals on euronics.de. List the products on the deals pages of EURONICS Germany (euronics.de, Angebote), one page at a time: article number (the id Get Euronics Germany product takes), link, name, brand, barcode number, the deal price and the struck-through price with its label (UVP) and saving in euros, rating as the stars of the card, picture and shipping cost. Without a tab it reads the main deals page, and returns in tabs the sales that page links to (for example handy-sale or fernseher-sale); pass one of their ids as tab to read that sale only (tabs is then empty). Returns the page count and has_next_page. A product of a deals page that shows no struck-through price is listed too, with list_price null. Texts are in German.

- Site: euronics.de
- Address: `reduck/euronics.de/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euronics.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euronics.de/list_deals
```

## Input

- `tab` (string, optional): A deals tab by its id from tabs, for example handy-sale. Omit for the main deals page.
- `page` (integer, optional): Page, from 1.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, optional)
- `page_count` (integer | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Euronics Germany deals" do?

List the products on the deals pages of EURONICS Germany (euronics.de, Angebote), one page at a time: article number (the id Get Euronics Germany product takes), link, name, brand, barcode number, the deal price and the struck-through price with its label (UVP) and saving in euros, rating as the stars of the card, picture and shipping cost. Without a tab it reads the main deals page, and returns in tabs the sales that page links to (for example handy-sale or fernseher-sale); pass one of their ids as tab to read that sale only (tabs is then empty). Returns the page count and has_next_page. A product of a deals page that shows no struck-through price is listed too, with list_price null. Texts are in German.

### How do I automatically list Euronics Germany deals on euronics.de?

Ask an AI agent connected to Reduck to run reduck/euronics.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.de/list_deals

### Is there a euronics.de API to list Euronics Germany deals?

You do not need one. "List Euronics Germany deals" drives the real euronics.de pages in a browser, so it works whether or not euronics.de offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, page_count, has_next_page.

### Do I need to be logged in to euronics.de?

No. It only uses pages of euronics.de that are reachable without signing in.

### Does it change anything on euronics.de, or only read data?

It only reads. It looks things up on euronics.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euronics.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euronics.de/list_deals
