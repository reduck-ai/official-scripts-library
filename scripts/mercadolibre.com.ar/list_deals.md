# List Mercado Libre Argentina deals

Automatically list Mercado Libre Argentina deals on mercadolibre.com.ar. List the products on Mercado Libre Argentina's deals page (Ofertas, mercadolibre.com.ar/ofertas), one page (about 50) at a time: each deal's listing id, catalog id, name, link, picture, price and price before the discount in Argentine pesos, discount label, badge, rating, seller and delivery line. Optional: a deals section by the id from tabs (for example supermercado), and a page number. Returns the deals sections the page links to in tabs. A page past the last returns an empty list. Run it from Argentina: the site answers for another country elsewhere.

- Site: mercadolibre.com.ar
- Address: `reduck/mercadolibre.com.ar/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercadolibre.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/list_deals
```

## Input

- `tab` (string, optional): A deals section, by its id from tabs (e.g. supermercado). Omit for the main deals page.
- `page` (integer, optional): Page of the deals list.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)

## FAQ

### What does "List Mercado Libre Argentina deals" do?

List the products on Mercado Libre Argentina's deals page (Ofertas, mercadolibre.com.ar/ofertas), one page (about 50) at a time: each deal's listing id, catalog id, name, link, picture, price and price before the discount in Argentine pesos, discount label, badge, rating, seller and delivery line. Optional: a deals section by the id from tabs (for example supermercado), and a page number. Returns the deals sections the page links to in tabs. A page past the last returns an empty list. Run it from Argentina: the site answers for another country elsewhere.

### How do I automatically list Mercado Libre Argentina deals on mercadolibre.com.ar?

Ask an AI agent connected to Reduck to run reduck/mercadolibre.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/list_deals

### Is there a mercadolibre.com.ar API to list Mercado Libre Argentina deals?

You do not need one. "List Mercado Libre Argentina deals" drives the real mercadolibre.com.ar pages in a browser, so it works whether or not mercadolibre.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals.

### Do I need to be logged in to mercadolibre.com.ar?

No. It only uses pages of mercadolibre.com.ar that are reachable without signing in.

### Does it change anything on mercadolibre.com.ar, or only read data?

It only reads. It looks things up on mercadolibre.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercadolibre.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercadolibre.com.ar/list_deals
