# List Cultura deals

Automatically list Cultura deals on cultura.com. List the products of one section of cultura.com's promotions page (Jeux et jouets, Jeux de société, Jeux vidéo, DVD & Blu-ray…), as their cards show them: name, link, picture, price, struck-through price when the card shows one, flag (for example "LE 2ÈME À -50%" or "BAISSE DE PRIX"), stock line, rating and review count. Returns the sections of the page in tabs: pass one id back as tab to read that section; without tab, the first section is read. A section is either a list with pages of 60 (pass page) or one page of carousels. A deal can be a multi-buy offer with no struck price. On a cloud browser, run it from France (country "FR", or a French phone). When Cultura refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: cultura.com
- Address: `reduck/cultura.com/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cultura.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cultura.com/list_deals
```

## Input

- `tab` (string, optional): A section of Cultura's promotions page, by its id from tabs (for example les-promotions/promotions-jeux-de-societe). Omit for the first section the page lists.
- `page` (integer, optional): Page of the section, 60 products per page, for a section with pages (total_pages).

## Output

- `tab` (string, required): The section read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sections of Cultura's promotions page.
- `deals` (array, required)
- `total_pages` (integer | null, optional): Null for a section that is one page of carousels.
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Cultura deals" do?

List the products of one section of cultura.com's promotions page (Jeux et jouets, Jeux de société, Jeux vidéo, DVD & Blu-ray…), as their cards show them: name, link, picture, price, struck-through price when the card shows one, flag (for example "LE 2ÈME À -50%" or "BAISSE DE PRIX"), stock line, rating and review count. Returns the sections of the page in tabs: pass one id back as tab to read that section; without tab, the first section is read. A section is either a list with pages of 60 (pass page) or one page of carousels. A deal can be a multi-buy offer with no struck price. On a cloud browser, run it from France (country "FR", or a French phone). When Cultura refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Cultura deals on cultura.com?

Ask an AI agent connected to Reduck to run reduck/cultura.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/list_deals

### Is there a cultura.com API to list Cultura deals?

You do not need one. "List Cultura deals" drives the real cultura.com pages in a browser, so it works whether or not cultura.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total_pages, has_next_page.

### Do I need to be logged in to cultura.com?

No. It only uses pages of cultura.com that are reachable without signing in.

### Does it change anything on cultura.com, or only read data?

It only reads. It looks things up on cultura.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cultura.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cultura.com/list_deals
