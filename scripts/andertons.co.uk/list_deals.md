# List Andertons deals

Automatically list Andertons deals on andertons.co.uk. List the products on offer at Andertons Music Co. (andertons.co.uk), from its offers pages: name, brand, price and price before the discount in pounds, stock line, rating, picture, link and promotion text. Without tab, it reads the All Offers page; tabs lists every offers page of the shop's menu (offers by category, Epic Deals, Clearance), each with the id to pass as tab. One call reads one page of 48 products. Nearly all show a price before the discount in list_price; the few whose offer is of another kind (cashback, a bundle price, a free gift) have list_price null, and promo_text says what the offer is. Offers change with the shop's sales; deals is empty when an offers page has none.

- Site: andertons.co.uk
- Address: `reduck/andertons.co.uk/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/andertons.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs (for example browse/clearance). Omit for All Offers.
- `page` (integer, optional): Page of the list, 48 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Most Relevant), price_asc, price_desc, newest (Recently Added), saving_percent and saving_value (Biggest Saving, in % and in £).
- `brand` (string, optional): Only this brand, as the shop writes it, for example Fender.
- `in_stock` (boolean, optional): Only the products in stock.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Andertons deals" do?

List the products on offer at Andertons Music Co. (andertons.co.uk), from its offers pages: name, brand, price and price before the discount in pounds, stock line, rating, picture, link and promotion text. Without tab, it reads the All Offers page; tabs lists every offers page of the shop's menu (offers by category, Epic Deals, Clearance), each with the id to pass as tab. One call reads one page of 48 products. Nearly all show a price before the discount in list_price; the few whose offer is of another kind (cashback, a bundle price, a free gift) have list_price null, and promo_text says what the offer is. Offers change with the shop's sales; deals is empty when an offers page has none.

### How do I automatically list Andertons deals on andertons.co.uk?

Ask an AI agent connected to Reduck to run reduck/andertons.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/list_deals

### Is there a andertons.co.uk API to list Andertons deals?

You do not need one. "List Andertons deals" drives the real andertons.co.uk pages in a browser, so it works whether or not andertons.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, brand, in_stock.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to andertons.co.uk?

No. It only uses pages of andertons.co.uk that are reachable without signing in.

### Does it change anything on andertons.co.uk, or only read data?

It only reads. It looks things up on andertons.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/andertons.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/andertons.co.uk/list_deals
