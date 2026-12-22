# List Empik deals

Automatically list Empik deals on empik.com. List the reduced products of empik.com (Poland), one page at a time: by default Empik's own "promocja" selection across the whole shop, or another of its deal selections passed as tab (megacena, najgorętsze okazje and the others that tabs lists). Each deal has its id, URL, name, price in PLN, the struck price and its label, the lowest price of the last 30 days, picture, rating, shipping line, delivery line, seller and badges; the ads Empik places in the listing come as it shows them, with sponsored true. Optional: a search query to narrow the selection, a sort and a page. An empty list when Empik has no product in that selection.

- Site: empik.com
- Address: `reduck/empik.com/list_deals`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/empik.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/empik.com/list_deals
```

## Input

- `tab` (string, optional): A deal selection by its id from tabs, e.g. promocja (the default), megacena, najgorętsze okazje.
- `page` (integer, optional): Result page (60 a page).
- `sort` (string, optional): Sort order, as in search-products.
- `query` (string, optional): Optional search text to narrow the selection.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)

## FAQ

### What does "List Empik deals" do?

List the reduced products of empik.com (Poland), one page at a time: by default Empik's own "promocja" selection across the whole shop, or another of its deal selections passed as tab (megacena, najgorętsze okazje and the others that tabs lists). Each deal has its id, URL, name, price in PLN, the struck price and its label, the lowest price of the last 30 days, picture, rating, shipping line, delivery line, seller and badges; the ads Empik places in the listing come as it shows them, with sponsored true. Optional: a search query to narrow the selection, a sort and a page. An empty list when Empik has no product in that selection.

### How do I automatically list Empik deals on empik.com?

Ask an AI agent connected to Reduck to run reduck/empik.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/empik.com/list_deals

### Is there a empik.com API to list Empik deals?

You do not need one. "List Empik deals" drives the real empik.com pages in a browser, so it works whether or not empik.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, query.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page.

### Do I need to be logged in to empik.com?

No. It only uses pages of empik.com that are reachable without signing in.

### Does it change anything on empik.com, or only read data?

It only reads. It looks things up on empik.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/empik.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/empik.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/empik.com/list_deals
