# List Abercrombie & Fitch sale products

Automatically list Abercrombie & Fitch sale products on abercrombie.com. List the products of a sale page of abercrombie.com (US store), the Sale entry of its menu by default, one page at a time: each product's id, URL, name, sale price and price before the discount in US dollars, the site's price line ("Was $90, now $76.50"), price type (promotion, clearance), extra promotion ("Extra 25% Off In Bag"), badges, colours and pictures. Also returns the page's title, total count, page count, sort options, and the sale pages the site's menu links to (tabs); pass a tab id back as tab to read that page. Sale pages change with the site's events.

- Site: abercrombie.com
- Address: `reduck/abercrombie.com/list_deals`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abercrombie.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/list_deals
```

## Input

- `tab` (string, optional): A sale page by its id from tabs (for example womens-secret-sale). Omit for the menu's Sale page.
- `page` (integer, optional): Result page. total_pages says when to stop.
- `sort` (string, optional): Sort order, from sort_options.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `title` (string | null, optional)
- `sort_options` (array, optional)

## FAQ

### What does "List Abercrombie & Fitch sale products" do?

List the products of a sale page of abercrombie.com (US store), the Sale entry of its menu by default, one page at a time: each product's id, URL, name, sale price and price before the discount in US dollars, the site's price line ("Was $90, now $76.50"), price type (promotion, clearance), extra promotion ("Extra 25% Off In Bag"), badges, colours and pictures. Also returns the page's title, total count, page count, sort options, and the sale pages the site's menu links to (tabs); pass a tab id back as tab to read that page. Sale pages change with the site's events.

### How do I automatically list Abercrombie & Fitch sale products on abercrombie.com?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/list_deals

### Is there a abercrombie.com API to list Abercrombie & Fitch sale products?

You do not need one. "List Abercrombie & Fitch sale products" drives the real abercrombie.com pages in a browser, so it works whether or not abercrombie.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, tabs, deals, title, currency, total_pages, sort_options, has_next_page, total_results.

### Do I need to be logged in to abercrombie.com?

No. It only uses pages of abercrombie.com that are reachable without signing in.

### Does it change anything on abercrombie.com, or only read data?

It only reads. It looks things up on abercrombie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abercrombie.com/list_deals
