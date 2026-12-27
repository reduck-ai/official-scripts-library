# List Answear.com deals

Automatically list Answear.com deals on answear.com. List the reduced products of Answear.com's Sale pages (Poland, prices in PLN), 80 a page: each product's id, URL, name, brand, price, regular price, lowest price of the last 30 days, badges, colour, sizes with their stock and pictures. Without a tab it reads the women's Sale page; tabs lists the Sale pages of the other sections (men, kids, home), and the caller passes one tab id back. Optional: sort and page. Returns the total count of the page.

- Site: answear.com
- Address: `reduck/answear.com/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/answear.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/answear.com/list_deals
```

## Input

- `tab` (string, optional): A Sale page by its id from tabs (sale-ona, sale-on, sale-dziecko, sale-home). Omit for the women's Sale page.
- `page` (integer, optional): Page of 80 products.
- `sort` (string, optional): Sort order. Omit for the shop's default (popularity).

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `total` (integer | null, optional)
- `currency` (string, optional)
- `next_page` (integer | null, optional)

## FAQ

### What does "List Answear.com deals" do?

List the reduced products of Answear.com's Sale pages (Poland, prices in PLN), 80 a page: each product's id, URL, name, brand, price, regular price, lowest price of the last 30 days, badges, colour, sizes with their stock and pictures. Without a tab it reads the women's Sale page; tabs lists the Sale pages of the other sections (men, kids, home), and the caller passes one tab id back. Optional: sort and page. Returns the total count of the page.

### How do I automatically list Answear.com deals on answear.com?

Ask an AI agent connected to Reduck to run reduck/answear.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/answear.com/list_deals

### Is there a answear.com API to list Answear.com deals?

You do not need one. "List Answear.com deals" drives the real answear.com pages in a browser, so it works whether or not answear.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, next_page.

### Do I need to be logged in to answear.com?

No. It only uses pages of answear.com that are reachable without signing in.

### Does it change anything on answear.com, or only read data?

It only reads. It looks things up on answear.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/answear.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/answear.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/answear.com/list_deals
