# List Buscalibre Argentina deals

Automatically list Buscalibre Argentina deals on buscalibre.com.ar. List the books on sale at buscalibre.com.ar (Argentina), one place of the site at a time: id, url, name, author, price in Argentine pesos, list_price, discount, images, rating, review_count, condition, badges and the section they are in. Without tab, it reads the first section of the site's "Ofertas" page. tabs lists every section of that page and every collection the home page promotes, with the id to pass as tab. A section has a single page, which can hold over 300 books: limit returns fewer, and total says how many there are. A collection can have more pages: pass next_cursor back as cursor, with the same tab, until it is null. A product with no struck-through price has a null list_price. Sections and collections change with the site's sales: a tab it no longer has is refused, with the ones it has now. Cards show no stock or delivery line; Get Buscalibre Argentina book gives them.

- Site: buscalibre.com.ar
- Address: `reduck/buscalibre.com.ar/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buscalibre.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/list_deals
```

## Input

- `tab` (string, optional): A place with deals, by its id from tabs. Omit for the first section of the "Ofertas" page.
- `limit` (integer, optional): The most deals to return from the page, in page order. Omit for all: a section can hold over 300. total says how many the page has.
- `cursor` (integer, optional): next_cursor of the previous page of a collection; 0 for the first. A section of the "Ofertas" page has a single page.

## Output

- `tab` (string | null, required): The id of the place that was read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): How many products the page shows in this place, before limit.
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Buscalibre Argentina deals" do?

List the books on sale at buscalibre.com.ar (Argentina), one place of the site at a time: id, url, name, author, price in Argentine pesos, list_price, discount, images, rating, review_count, condition, badges and the section they are in. Without tab, it reads the first section of the site's "Ofertas" page. tabs lists every section of that page and every collection the home page promotes, with the id to pass as tab. A section has a single page, which can hold over 300 books: limit returns fewer, and total says how many there are. A collection can have more pages: pass next_cursor back as cursor, with the same tab, until it is null. A product with no struck-through price has a null list_price. Sections and collections change with the site's sales: a tab it no longer has is refused, with the ones it has now. Cards show no stock or delivery line; Get Buscalibre Argentina book gives them.

### How do I automatically list Buscalibre Argentina deals on buscalibre.com.ar?

Ask an AI agent connected to Reduck to run reduck/buscalibre.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/list_deals

### Is there a buscalibre.com.ar API to list Buscalibre Argentina deals?

You do not need one. "List Buscalibre Argentina deals" drives the real buscalibre.com.ar pages in a browser, so it works whether or not buscalibre.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, limit, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to buscalibre.com.ar?

No. It only uses pages of buscalibre.com.ar that are reachable without signing in.

### Does it change anything on buscalibre.com.ar, or only read data?

It only reads. It looks things up on buscalibre.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buscalibre.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buscalibre.com.ar/list_deals
