# List Gifi deals

Automatically list Gifi deals on gifi.fr. List the products of a section of Gifi.fr's "Offres du moment", one page at a time, as the page lists them: each product's id, name, link, price and crossed price before the discount in euros (null when the page draws none), availability, category, picture and seller. Returns the sections the site links to now in tabs (for example Opération Noël, Réveillon); pass one's id as tab to read it, or omit tab for the first one. A section that no longer exists is refused with the list of current ones. Sections change with each sale. Stop paging when has_next_page is false.

- Site: gifi.fr
- Address: `reduck/gifi.fr/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gifi.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gifi.fr/list_deals
```

## Input

- `tab` (string, optional): A deals section by its id from tabs (for example operation-noel). Omit for the first section the site links to.
- `page` (integer, optional): Page of the section, starting at 1.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string, optional)
- `last_page` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Gifi deals" do?

List the products of a section of Gifi.fr's "Offres du moment", one page at a time, as the page lists them: each product's id, name, link, price and crossed price before the discount in euros (null when the page draws none), availability, category, picture and seller. Returns the sections the site links to now in tabs (for example Opération Noël, Réveillon); pass one's id as tab to read it, or omit tab for the first one. A section that no longer exists is refused with the list of current ones. Sections change with each sale. Stop paging when has_next_page is false.

### How do I automatically list Gifi deals on gifi.fr?

Ask an AI agent connected to Reduck to run reduck/gifi.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gifi.fr/list_deals

### Is there a gifi.fr API to list Gifi deals?

You do not need one. "List Gifi deals" drives the real gifi.fr pages in a browser, so it works whether or not gifi.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, last_page, has_next_page, total_results.

### Do I need to be logged in to gifi.fr?

No. It only uses pages of gifi.fr that are reachable without signing in.

### Does it change anything on gifi.fr, or only read data?

It only reads. It looks things up on gifi.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gifi.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gifi.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gifi.fr/list_deals
