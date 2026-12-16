# List Smyths Toys deals

Automatically list Smyths Toys deals on smythstoys.com. List the products of the deals page of the German store of Smyths Toys (Angebote, smythstoys.com/de), or of one of its sections (current offers, Super Preise, Top Toys, seasonal sales) by the id from tabs, 60 products a page, with the site's sort orders. Each product gives its id, URL, name, price in euros, the crossed-out earlier price and discount badge when the card shows them, the manufacturer's recommended price (UVP), other badges such as "Nimm 3, zahl 2", picture and rating. A product of the deals page that shows no earlier price has list_price null. Also returns the sections the page lists, as tabs, and has_next_page. When Smyths refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: smythstoys.com
- Address: `reduck/smythstoys.com/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smythstoys.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs (for example angebote/super-preise/c/super-preise). Omit for the whole deals page, Angebote.
- `page` (integer, optional): Page of 60 products. has_next_page says when to stop.
- `sort` (string, optional): Sort order: score desc,bestsellerRating asc (Bestseller, the default), priceValue asc, priceValue desc, rating asc, rating desc, creationDate_dt desc (newest).

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sections the deals page lists (Aktuelle Angebote, Super Preise, Top Toys, seasonal sales): pass an id back as tab.
- `deals` (array, required): The products of the deals page or section, in page order.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `tab` (string | null, optional)
- `sorts` (array, optional)
- `title` (string | null, optional)

## FAQ

### What does "List Smyths Toys deals" do?

List the products of the deals page of the German store of Smyths Toys (Angebote, smythstoys.com/de), or of one of its sections (current offers, Super Preise, Top Toys, seasonal sales) by the id from tabs, 60 products a page, with the site's sort orders. Each product gives its id, URL, name, price in euros, the crossed-out earlier price and discount badge when the card shows them, the manufacturer's recommended price (UVP), other badges such as "Nimm 3, zahl 2", picture and rating. A product of the deals page that shows no earlier price has list_price null. Also returns the sections the page lists, as tabs, and has_next_page. When Smyths refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Smyths Toys deals on smythstoys.com?

Ask an AI agent connected to Reduck to run reduck/smythstoys.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/list_deals

### Is there a smythstoys.com API to list Smyths Toys deals?

You do not need one. "List Smyths Toys deals" drives the real smythstoys.com pages in a browser, so it works whether or not smythstoys.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, sorts, title, currency, has_next_page, total_results.

### Do I need to be logged in to smythstoys.com?

No. It only uses pages of smythstoys.com that are reachable without signing in.

### Does it change anything on smythstoys.com, or only read data?

It only reads. It looks things up on smythstoys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smythstoys.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smythstoys.com/list_deals
