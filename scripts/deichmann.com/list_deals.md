# List Deichmann deals

Automatically list Deichmann deals on deichmann.com. List the reduced products of the German Deichmann shop's Sale pages (deichmann.com/de-de), 24 a page: each deal's id, URL, name (brand and model), price, the struck-through price before the sale, the discount badge (for example "-50%"), the 30-day lowest price the card shows, currency, badges, colour, pictures and whether it is sold out. tabs lists the Sale pages the site links to (all, women, men, children); pass one id back as tab to read that page only, without it the main Sale page. Sorts: default, new-desc, price-asc, price-desc, reduction-desc. Pass page for the next page; has_next_page says when to stop. Cards show no rating or delivery line: those fields are null.

- Site: deichmann.com
- Address: `reduck/deichmann.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deichmann.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deichmann.com/list_deals
```

## Input

- `tab` (string, optional): A Sale page by its id from tabs, for example "damen/sale-567". Omit for the main Sale page.
- `page` (integer, optional): Result page, 24 deals a page.
- `sort` (string, optional): Sort order: default (most relevant), new-desc, price-asc, price-desc, reduction-desc (highest discount).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `tab_name` (string | null, optional)

## FAQ

### What does "List Deichmann deals" do?

List the reduced products of the German Deichmann shop's Sale pages (deichmann.com/de-de), 24 a page: each deal's id, URL, name (brand and model), price, the struck-through price before the sale, the discount badge (for example "-50%"), the 30-day lowest price the card shows, currency, badges, colour, pictures and whether it is sold out. tabs lists the Sale pages the site links to (all, women, men, children); pass one id back as tab to read that page only, without it the main Sale page. Sorts: default, new-desc, price-asc, price-desc, reduction-desc. Pass page for the next page; has_next_page says when to stop. Cards show no rating or delivery line: those fields are null.

### How do I automatically list Deichmann deals on deichmann.com?

Ask an AI agent connected to Reduck to run reduck/deichmann.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deichmann.com/list_deals

### Is there a deichmann.com API to list Deichmann deals?

You do not need one. "List Deichmann deals" drives the real deichmann.com pages in a browser, so it works whether or not deichmann.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, tab_name, has_next_page, total_results.

### Do I need to be logged in to deichmann.com?

No. It only uses pages of deichmann.com that are reachable without signing in.

### Does it change anything on deichmann.com, or only read data?

It only reads. It looks things up on deichmann.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deichmann.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deichmann.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deichmann.com/list_deals
