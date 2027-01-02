# List alpiniste.fr deals (Outlet)

Automatically list alpiniste.fr deals (Outlet) on alpiniste.fr. The reduced products of the outdoor shop alpiniste.fr, from its Outlet, 72 a page. Returns deals (each with url, id, brand, name, category, price, the price as the card writes it, list_price struck through, discount badge, colors, rating, review_count, images) and tabs: the Outlet sections the shop's menu lists (men, women, kids, climbing, cycling, ski and more), each with its name and the id to pass back as tab to read that section only. Without tab, it reads the whole Outlet.

- Site: alpiniste.fr
- Address: `reduck/alpiniste.fr/list_deals`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpiniste.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/list_deals
```

## Input

- `tab` (string, optional): An Outlet section id from tabs, such as "pour--femme" or "escalade". Empty or absent for the whole Outlet.
- `page` (integer, optional): Result page, 72 products a page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `tab` (string | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List alpiniste.fr deals (Outlet)" do?

The reduced products of the outdoor shop alpiniste.fr, from its Outlet, 72 a page. Returns deals (each with url, id, brand, name, category, price, the price as the card writes it, list_price struck through, discount badge, colors, rating, review_count, images) and tabs: the Outlet sections the shop's menu lists (men, women, kids, climbing, cycling, ski and more), each with its name and the id to pass back as tab to read that section only. Without tab, it reads the whole Outlet.

### How do I automatically list alpiniste.fr deals (Outlet) on alpiniste.fr?

Ask an AI agent connected to Reduck to run reduck/alpiniste.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/list_deals

### Is there a alpiniste.fr API to list alpiniste.fr deals (Outlet)?

You do not need one. "List alpiniste.fr deals (Outlet)" drives the real alpiniste.fr pages in a browser, so it works whether or not alpiniste.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to alpiniste.fr?

No. It only uses pages of alpiniste.fr that are reachable without signing in.

### Does it change anything on alpiniste.fr, or only read data?

It only reads. It looks things up on alpiniste.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpiniste.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpiniste.fr/list_deals
