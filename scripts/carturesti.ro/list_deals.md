# List Cărturești deals

Automatically list Cărturești deals on carturesti.ro. List the products on offer at Cărturești (Romanian bookshop), one page at a time. Without tab, it reads the offer that the site puts first in its menu (reduced prices on books, games, gifts and stationery). tabs gives every offer and "special price" shelf of the menu, with the id to pass as tab. Returns tab, url, page, total, has_next_page, deals and tabs. Each deal has its id and url (both work in Get Cărturești product), name, by (author or brand), price in lei (RON), discount as the card shows it (for example "50%"), availability, delivery_24h, badges and images. A card shows the discount but not the price before it: list_price is null here, and Get Cărturești product gives it. Some offers work in the cart ("1+1", "2+1") or are only a selection (pre-orders): their products have no discount of their own. Offers change with the season; deals is empty when an offer has no product.

- Site: carturesti.ro
- Address: `reduck/carturesti.ro/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carturesti.ro/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/list_deals
```

## Input

- `tab` (string, optional): An offer or shelf, by its id from tabs, for example special-price-109 (books at a special price). Omit for the offer the site puts first.
- `page` (integer, optional): Page of the offer. has_next_page says when to stop.
- `per_page` (integer, optional): Products on a page.

## Output

- `tab` (string, required): The id of the offer that was read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Cărturești deals" do?

List the products on offer at Cărturești (Romanian bookshop), one page at a time. Without tab, it reads the offer that the site puts first in its menu (reduced prices on books, games, gifts and stationery). tabs gives every offer and "special price" shelf of the menu, with the id to pass as tab. Returns tab, url, page, total, has_next_page, deals and tabs. Each deal has its id and url (both work in Get Cărturești product), name, by (author or brand), price in lei (RON), discount as the card shows it (for example "50%"), availability, delivery_24h, badges and images. A card shows the discount but not the price before it: list_price is null here, and Get Cărturești product gives it. Some offers work in the cart ("1+1", "2+1") or are only a selection (pre-orders): their products have no discount of their own. Offers change with the season; deals is empty when an offer has no product.

### How do I automatically list Cărturești deals on carturesti.ro?

Ask an AI agent connected to Reduck to run reduck/carturesti.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/list_deals

### Is there a carturesti.ro API to list Cărturești deals?

You do not need one. "List Cărturești deals" drives the real carturesti.ro pages in a browser, so it works whether or not carturesti.ro offers an API for this.

### What information do I need to provide?

Optional: tab, page, per_page.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_next_page.

### Do I need to be logged in to carturesti.ro?

No. It only uses pages of carturesti.ro that are reachable without signing in.

### Does it change anything on carturesti.ro, or only read data?

It only reads. It looks things up on carturesti.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carturesti.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carturesti.ro/list_deals
