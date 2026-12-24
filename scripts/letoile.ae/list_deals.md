# List Letoile UAE deals

Automatically list Letoile UAE deals on letoile.ae. List the products of a promotion of the Letoile UAE beauty store (letoile.ae), one page of 16 at a time: each product's id, URL, name, brand, variant line, price and the struck price before the discount with its discount badge (for example "−70%"), currency (AED), pictures and stock line. Also returns the promotions the site lists on its Promotions page as tabs, each with its id and name; pass an id as tab to read that promotion. Without tab, it reads the first promotion of that page (today "Special Prices on Your Dream Gifts"). A promotion that is only a text page (free delivery, bonus points) is refused with an error that says so. A product of the promotion that the page shows without a struck price has list_price null. Pass page for the next page; has_next_page says when to stop.

- Site: letoile.ae
- Address: `reduck/letoile.ae/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/letoile.ae/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/letoile.ae/list_deals
```

## Input

- `tab` (string, optional): A promotion by its id from tabs, for example spec-price or gifts. Omit for the first promotion of the site's Promotions page.
- `page` (integer, optional): Page of 16 products.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string | null, optional)
- `last_page` (integer | null, optional)
- `tab_label` (string | null, optional)

## FAQ

### What does "List Letoile UAE deals" do?

List the products of a promotion of the Letoile UAE beauty store (letoile.ae), one page of 16 at a time: each product's id, URL, name, brand, variant line, price and the struck price before the discount with its discount badge (for example "−70%"), currency (AED), pictures and stock line. Also returns the promotions the site lists on its Promotions page as tabs, each with its id and name; pass an id as tab to read that promotion. Without tab, it reads the first promotion of that page (today "Special Prices on Your Dream Gifts"). A promotion that is only a text page (free delivery, bonus points) is refused with an error that says so. A product of the promotion that the page shows without a struck price has list_price null. Pass page for the next page; has_next_page says when to stop.

### How do I automatically list Letoile UAE deals on letoile.ae?

Ask an AI agent connected to Reduck to run reduck/letoile.ae/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/letoile.ae/list_deals

### Is there a letoile.ae API to list Letoile UAE deals?

You do not need one. "List Letoile UAE deals" drives the real letoile.ae pages in a browser, so it works whether or not letoile.ae offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, last_page, tab_label, has_next_page.

### Do I need to be logged in to letoile.ae?

No. It only uses pages of letoile.ae that are reachable without signing in.

### Does it change anything on letoile.ae, or only read data?

It only reads. It looks things up on letoile.ae and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/letoile.ae/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/letoile.ae/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/letoile.ae/list_deals
