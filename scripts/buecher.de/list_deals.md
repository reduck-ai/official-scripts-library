# List bücher.de deals

Automatically list bücher.de deals on buecher.de. The reduced products of the German store bücher.de, from its SALE page: every product on sale, 24 at a time, or one of its SALE sections (books, English books, toys, eBooks, films, calendars, stationery, audiobooks, gifts) by an id from tabs. For each product: id, link, name, authors, format, price, struck-through earlier price, availability, badges such as the discount, rating, review count and picture. Pass next_cursor back as cursor for the next products; it is null on the last page, and for a section that shows all its products at once.

- Site: buecher.de
- Address: `reduck/buecher.de/list_deals`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buecher.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buecher.de/list_deals
```

## Input

- `tab` (string, optional): A SALE section, by its id from tabs of an earlier run. Leave it out for all products on sale.
- `cursor` (string, optional): next_cursor of the previous page, with the same tab. Leave it out for the first page.

## Output

- `tab` (string, required): The id of the section read.
- `url` (string, required)
- `tabs` (array | null, required): The sections of the SALE page, on a run with no tab and no cursor. Null on the others: the site lists them on that page only.
- `deals` (array, required)
- `page_text` (string | null, required): The page as the site writes it, for example Seite 1 von 42.
- `total_text` (string | null, required): The count of products as the site writes it.
- `next_cursor` (string | null, required)

## FAQ

### What does "List bücher.de deals" do?

The reduced products of the German store bücher.de, from its SALE page: every product on sale, 24 at a time, or one of its SALE sections (books, English books, toys, eBooks, films, calendars, stationery, audiobooks, gifts) by an id from tabs. For each product: id, link, name, authors, format, price, struck-through earlier price, availability, badges such as the discount, rating, review count and picture. Pass next_cursor back as cursor for the next products; it is null on the last page, and for a section that shows all its products at once.

### How do I automatically list bücher.de deals on buecher.de?

Ask an AI agent connected to Reduck to run reduck/buecher.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buecher.de/list_deals

### Is there a buecher.de API to list bücher.de deals?

You do not need one. "List bücher.de deals" drives the real buecher.de pages in a browser, so it works whether or not buecher.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, page_text, total_text, next_cursor.

### Do I need to be logged in to buecher.de?

No. It only uses pages of buecher.de that are reachable without signing in.

### Does it change anything on buecher.de, or only read data?

It only reads. It looks things up on buecher.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buecher.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buecher.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buecher.de/list_deals
