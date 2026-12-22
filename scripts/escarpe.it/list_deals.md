# List escarpe.it deals

Automatically list escarpe.it deals on escarpe.it. List the reduced products of escarpe.it, the Italian shoe and fashion shop, from its SCONTI page (the products at least 10% below their price), one page of up to 72 at a time, with the page's sort (newest, lowest or highest price). Each deal has its id, link, brand, name as the card writes it, price in euros, the regular price and the lowest price of the last 30 days that the card strikes through with their discounts, pictures, badges, colour and whether it is sponsored. Returns the result count, the page count, and the sections of the page (Donna, Uomo, Bambini…) in tabs: pass one's id as tab to read it only. Pass page for the next pages.

- Site: escarpe.it
- Address: `reduck/escarpe.it/list_deals`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/escarpe.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/escarpe.it/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs (for example donna). Omit for all deals.
- `page` (integer, optional): Result page, 72 products a page.
- `sort` (string, optional): The page's "Ordina per": created-desc (Novità, newest first), price-asc (Prezzo più basso), price-desc (Prezzo più alto). Omit for the site's own order.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `tab` (string | null, optional)
- `heading` (string | null, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List escarpe.it deals" do?

List the reduced products of escarpe.it, the Italian shoe and fashion shop, from its SCONTI page (the products at least 10% below their price), one page of up to 72 at a time, with the page's sort (newest, lowest or highest price). Each deal has its id, link, brand, name as the card writes it, price in euros, the regular price and the lowest price of the last 30 days that the card strikes through with their discounts, pictures, badges, colour and whether it is sponsored. Returns the result count, the page count, and the sections of the page (Donna, Uomo, Bambini…) in tabs: pass one's id as tab to read it only. Pass page for the next pages.

### How do I automatically list escarpe.it deals on escarpe.it?

Ask an AI agent connected to Reduck to run reduck/escarpe.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/escarpe.it/list_deals

### Is there a escarpe.it API to list escarpe.it deals?

You do not need one. "List escarpe.it deals" drives the real escarpe.it pages in a browser, so it works whether or not escarpe.it offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, heading, currency, total_pages, total_results.

### Do I need to be logged in to escarpe.it?

No. It only uses pages of escarpe.it that are reachable without signing in.

### Does it change anything on escarpe.it, or only read data?

It only reads. It looks things up on escarpe.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/escarpe.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/escarpe.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/escarpe.it/list_deals
