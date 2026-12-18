# List Boozt deals

Automatically list Boozt deals on boozt.com. List the reduced products of Boozt's deals pages (Swiss store, prices in CHF), 80 a page: each product's id, URL, name, brand, deal price and price before the discount as the card shows them, the deal line ("CHF 67.60 mit 35% Deal"), badges, pictures, colour, sizes and stock flag. Without a tab it reads the women's deals page; tabs lists the deals pages of each department (Damen, Herren, Kinder, Wohnen) and the categories of the page read, each with the id to pass back as tab. Sort: popular (default), newest, best_deals, price_asc, price_desc, bestseller. Prices shown are those with Boozt's deal switch on, its default; the deal applies from 2 items for CHF 69 in total. When Boozt refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: boozt.com
- Address: `reduck/boozt.com/list_deals`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boozt.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boozt.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, for example herrenmode/angebote or damenmode/deals/schuhe. Default: damenmode/deals (Damen, Angebote).
- `page` (integer, optional): Page of 80 products; page_count says how many there are.
- `sort` (string, optional): popular (Beliebt), newest (Neuheiten), best_deals (Beste Angebote), price_asc, price_desc, bestseller.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `sort` (string | null, optional): The sort the page applied, in its words.
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `page_count` (integer | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Boozt deals" do?

List the reduced products of Boozt's deals pages (Swiss store, prices in CHF), 80 a page: each product's id, URL, name, brand, deal price and price before the discount as the card shows them, the deal line ("CHF 67.60 mit 35% Deal"), badges, pictures, colour, sizes and stock flag. Without a tab it reads the women's deals page; tabs lists the deals pages of each department (Damen, Herren, Kinder, Wohnen) and the categories of the page read, each with the id to pass back as tab. Sort: popular (default), newest, best_deals, price_asc, price_desc, bestseller. Prices shown are those with Boozt's deal switch on, its default; the deal applies from 2 items for CHF 69 in total. When Boozt refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Boozt deals on boozt.com?

Ask an AI agent connected to Reduck to run reduck/boozt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boozt.com/list_deals

### Is there a boozt.com API to list Boozt deals?

You do not need one. "List Boozt deals" drives the real boozt.com pages in a browser, so it works whether or not boozt.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, title, total, currency, page_count, has_next_page.

### Do I need to be logged in to boozt.com?

No. It only uses pages of boozt.com that are reachable without signing in.

### Does it change anything on boozt.com, or only read data?

It only reads. It looks things up on boozt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boozt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boozt.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boozt.com/list_deals
