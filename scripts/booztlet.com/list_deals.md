# List Booztlet deals

Automatically list Booztlet deals on booztlet.com. List the reduced products of Booztlet's campaign pages (Kampagnen, German store, prices in EUR), 80 a page: each product's id, URL, name, brand, reduced price and price before the discount as the card shows them, the discount line ("12.00 € mit 80% Rabatt"), badges, pictures, colour, sizes and stock flag, plus the total and page count. Without a tab it reads the page of all campaigns; tabs lists the campaign pages of each department (Damen, Herren, Kinder, Wohnen) and the categories of the page read, each with the id to pass back as tab. Sort: popular (default), newest, best_deals, price_asc, price_desc, bestseller. Prices shown are those with Booztlet's discount switch on, its default.

- Site: booztlet.com
- Address: `reduck/booztlet.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/booztlet.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/booztlet.com/list_deals
```

## Input

- `tab` (string, optional): A campaign page by its id from tabs, for example kampagnen/herren. Default: kampagnen (all campaigns).
- `page` (integer, optional): Page of 80 products; page_count says how many there are.
- `sort` (string, optional): popular (Beliebt), newest (Neuheiten), best_deals (Höchster Rabatt), price_asc (Niedrigster Preis), price_desc (Höchster Preis), bestseller.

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

### What does "List Booztlet deals" do?

List the reduced products of Booztlet's campaign pages (Kampagnen, German store, prices in EUR), 80 a page: each product's id, URL, name, brand, reduced price and price before the discount as the card shows them, the discount line ("12.00 € mit 80% Rabatt"), badges, pictures, colour, sizes and stock flag, plus the total and page count. Without a tab it reads the page of all campaigns; tabs lists the campaign pages of each department (Damen, Herren, Kinder, Wohnen) and the categories of the page read, each with the id to pass back as tab. Sort: popular (default), newest, best_deals, price_asc, price_desc, bestseller. Prices shown are those with Booztlet's discount switch on, its default.

### How do I automatically list Booztlet deals on booztlet.com?

Ask an AI agent connected to Reduck to run reduck/booztlet.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booztlet.com/list_deals

### Is there a booztlet.com API to list Booztlet deals?

You do not need one. "List Booztlet deals" drives the real booztlet.com pages in a browser, so it works whether or not booztlet.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, title, total, currency, page_count, has_next_page.

### Do I need to be logged in to booztlet.com?

No. It only uses pages of booztlet.com that are reachable without signing in.

### Does it change anything on booztlet.com, or only read data?

It only reads. It looks things up on booztlet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/booztlet.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booztlet.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/booztlet.com/list_deals
