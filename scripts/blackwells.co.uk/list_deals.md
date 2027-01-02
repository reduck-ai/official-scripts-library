# List Blackwell's deals

Automatically list Blackwell's deals on blackwells.co.uk. List the books that Blackwell's (blackwells.co.uk), the UK bookshop, sells below their recommended retail price (RRP). The shop has no sale page, so this reads a page of its menu and gives the books that show a struck-through RRP: the bestsellers by default, or a category or collection by its id from tabs. Each deal has its price, its RRP, its saving, its author, format, cover and link. deals is empty when no book of that page is reduced: go on with next_cursor, which is null on the last page. books_on_page counts the books read, reduced or not. Prices include delivery to the country the browser is in, in its currency; ships_to names that place.

- Site: blackwells.co.uk
- Address: `reduck/blackwells.co.uk/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blackwells.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/list_deals
```

## Input

- `tab` (string, optional): A page of the shop's menu, by its id from tabs, for example category/F (all fiction).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The bestsellers, categories and collections of the shop's menu.
- `deals` (array, required)
- `title` (string | null, optional): The heading of the page read.
- `next_cursor` (integer | null, optional)
- `books_on_page` (integer, optional)

## FAQ

### What does "List Blackwell's deals" do?

List the books that Blackwell's (blackwells.co.uk), the UK bookshop, sells below their recommended retail price (RRP). The shop has no sale page, so this reads a page of its menu and gives the books that show a struck-through RRP: the bestsellers by default, or a category or collection by its id from tabs. Each deal has its price, its RRP, its saving, its author, format, cover and link. deals is empty when no book of that page is reduced: go on with next_cursor, which is null on the last page. books_on_page counts the books read, reduced or not. Prices include delivery to the country the browser is in, in its currency; ships_to names that place.

### How do I automatically list Blackwell's deals on blackwells.co.uk?

Ask an AI agent connected to Reduck to run reduck/blackwells.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/list_deals

### Is there a blackwells.co.uk API to list Blackwell's deals?

You do not need one. "List Blackwell's deals" drives the real blackwells.co.uk pages in a browser, so it works whether or not blackwells.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, books_on_page.

### Do I need to be logged in to blackwells.co.uk?

No. It only uses pages of blackwells.co.uk that are reachable without signing in.

### Does it change anything on blackwells.co.uk, or only read data?

It only reads. It looks things up on blackwells.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blackwells.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blackwells.co.uk/list_deals
