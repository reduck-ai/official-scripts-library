# List Bricomarche deals

Automatically list Bricomarche deals on bricomarche.pl. List the products of the deals pages of Bricomarché Poland (bricomarche.pl), about 20 a page: "Promocje i wyprzedaże" by default, or another deals page by its id from tabs ("Okazje online", "Wyprzedaż Online"). Each product has its URL, id, name, price and struck-through price in PLN when the card shows one, pictures, availability lines, rating, review count, labels ("Okazja online", "Hot Cena Online") and brand. Returns tabs, total (the count the page states), page and total_pages.

- Site: bricomarche.pl
- Address: `reduck/bricomarche.pl/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricomarche.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Default: promocje.
- `page` (integer, optional): Page of the list; total_pages says how many there are.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `currency` (string, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "List Bricomarche deals" do?

List the products of the deals pages of Bricomarché Poland (bricomarche.pl), about 20 a page: "Promocje i wyprzedaże" by default, or another deals page by its id from tabs ("Okazje online", "Wyprzedaż Online"). Each product has its URL, id, name, price and struck-through price in PLN when the card shows one, pictures, availability lines, rating, review count, labels ("Okazja online", "Hot Cena Online") and brand. Returns tabs, total (the count the page states), page and total_pages.

### How do I automatically list Bricomarche deals on bricomarche.pl?

Ask an AI agent connected to Reduck to run reduck/bricomarche.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/list_deals

### Is there a bricomarche.pl API to list Bricomarche deals?

You do not need one. "List Bricomarche deals" drives the real bricomarche.pl pages in a browser, so it works whether or not bricomarche.pl offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, total_pages.

### Do I need to be logged in to bricomarche.pl?

No. It only uses pages of bricomarche.pl that are reachable without signing in.

### Does it change anything on bricomarche.pl, or only read data?

It only reads. It looks things up on bricomarche.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricomarche.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricomarche.pl/list_deals
