# List gizala.com.tr deals

Automatically list gizala.com.tr deals on gizala.com.tr. List the reduced products of gizala.com.tr's sale page ("İndirimde!"), a Turkish shop of consoles, games and figures, one page of 24 at a time: each product's id, name, URL, price and price before the discount in Turkish lira, discount badge (for example "%26") and pictures, with the page number and the count of pages. tabs lists the site's deals pages; pass an id from it as tab. When the shop has no reduced product, deals is empty.

- Site: gizala.com.tr
- Address: `reduck/gizala.com.tr/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gizala.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/list_deals
```

## Input

- `tab` (string, optional): A deals page of the site, by its id from tabs: indirimde (the sale page).
- `page` (integer, optional): Page of the list, 24 products a page. total_pages says how many there are.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List gizala.com.tr deals" do?

List the reduced products of gizala.com.tr's sale page ("İndirimde!"), a Turkish shop of consoles, games and figures, one page of 24 at a time: each product's id, name, URL, price and price before the discount in Turkish lira, discount badge (for example "%26") and pictures, with the page number and the count of pages. tabs lists the site's deals pages; pass an id from it as tab. When the shop has no reduced product, deals is empty.

### How do I automatically list gizala.com.tr deals on gizala.com.tr?

Ask an AI agent connected to Reduck to run reduck/gizala.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/list_deals

### Is there a gizala.com.tr API to list gizala.com.tr deals?

You do not need one. "List gizala.com.tr deals" drives the real gizala.com.tr pages in a browser, so it works whether or not gizala.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_pages, has_next_page.

### Do I need to be logged in to gizala.com.tr?

No. It only uses pages of gizala.com.tr that are reachable without signing in.

### Does it change anything on gizala.com.tr, or only read data?

It only reads. It looks things up on gizala.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gizala.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gizala.com.tr/list_deals
