# List Bertrand deals

Automatically list Bertrand deals on bertrand.pt. List the books Bertrand (bertrand.pt), Portugal's bookshop, sells below their regular price on its current campaign pages (for example the Christmas sale "Livros para o Natal até -50%"): each book's id, URL, title, author, price and price before the discount in euros, badge (for example "10% imediato", "50% cartão"), labels such as "portes grátis", picture, rating and review count. Without tab, it reads the campaign the site puts first in its menu, or its first section when the campaign's own page lists no reduced book. Returns the campaign's sections in tabs: pass one id back as tab to read that section. An empty list when the page lists no reduced book.

- Site: bertrand.pt
- Address: `reduck/bertrand.pt/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bertrand.pt/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/list_deals
```

## Input

- `tab` (string, optional): A section of the campaign, by its id from tabs (for example natal-literatura). Omit for the campaign the site puts first.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `currency` (string | null, optional)

## FAQ

### What does "List Bertrand deals" do?

List the books Bertrand (bertrand.pt), Portugal's bookshop, sells below their regular price on its current campaign pages (for example the Christmas sale "Livros para o Natal até -50%"): each book's id, URL, title, author, price and price before the discount in euros, badge (for example "10% imediato", "50% cartão"), labels such as "portes grátis", picture, rating and review count. Without tab, it reads the campaign the site puts first in its menu, or its first section when the campaign's own page lists no reduced book. Returns the campaign's sections in tabs: pass one id back as tab to read that section. An empty list when the page lists no reduced book.

### How do I automatically list Bertrand deals on bertrand.pt?

Ask an AI agent connected to Reduck to run reduck/bertrand.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/list_deals

### Is there a bertrand.pt API to list Bertrand deals?

You do not need one. "List Bertrand deals" drives the real bertrand.pt pages in a browser, so it works whether or not bertrand.pt offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, currency.

### Do I need to be logged in to bertrand.pt?

No. It only uses pages of bertrand.pt that are reachable without signing in.

### Does it change anything on bertrand.pt, or only read data?

It only reads. It looks things up on bertrand.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bertrand.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bertrand.pt/list_deals
