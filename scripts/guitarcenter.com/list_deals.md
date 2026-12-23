# List Guitar Center deals

Automatically list Guitar Center deals on guitarcenter.com. List the products of guitarcenter.com's All Deals page, 24 a page: each deal's item number, URL, name, price, struck-through list price, price text as the card writes it, pictures, rating, review count, condition and badges (On Sale, "$100 off", Price Drop, Daily Pick). Returns the deals page's tabs (Electric Guitars, Keyboards, Drums…): pass a tab's id as tab to list that category's deals only. Pass page for the next pages while has_next_page is true.

- Site: guitarcenter.com
- Address: `reduck/guitarcenter.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/guitarcenter.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs (for example Drum-Deals.gc). Omit for All Deals.
- `page` (integer, optional): Result page, 24 deals a page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `total_pages` (integer, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List Guitar Center deals" do?

List the products of guitarcenter.com's All Deals page, 24 a page: each deal's item number, URL, name, price, struck-through list price, price text as the card writes it, pictures, rating, review count, condition and badges (On Sale, "$100 off", Price Drop, Daily Pick). Returns the deals page's tabs (Electric Guitars, Keyboards, Drums…): pass a tab's id as tab to list that category's deals only. Pass page for the next pages while has_next_page is true.

### How do I automatically list Guitar Center deals on guitarcenter.com?

Ask an AI agent connected to Reduck to run reduck/guitarcenter.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/list_deals

### Is there a guitarcenter.com API to list Guitar Center deals?

You do not need one. "List Guitar Center deals" drives the real guitarcenter.com pages in a browser, so it works whether or not guitarcenter.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to guitarcenter.com?

No. It only uses pages of guitarcenter.com that are reachable without signing in.

### Does it change anything on guitarcenter.com, or only read data?

It only reads. It looks things up on guitarcenter.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/guitarcenter.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/guitarcenter.com/list_deals
