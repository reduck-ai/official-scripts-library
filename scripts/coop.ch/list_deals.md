# List coop.ch promotions

Automatically list coop.ch promotions on coop.ch. List the products on promotion at the online supermarket of Coop Switzerland (coop.ch), one page of 15, 30 or 60 at a time, from its page of all promotions or one of its sections (fruit and vegetables, drinks, wine, household...). Each deal gives the article number, link, name, brand, pack size, price in Swiss francs (CHF), the price before the reduction, the promotion tag as the card writes it, unit price, rating, review count, labels, picture, and whether it can be ordered online. A promotion that starts at several pieces ("30% ab 2") shows the price of one piece and no earlier price: list_price is then null; a few promotions are extra loyalty points or a permanent low price ("Superpreis"). Returns the sections in tabs: pass a tab's id to read it. Pass next_page back as page; it is null on the last page. A section with no promotion today returns an empty list. Texts are in German, or in French, Italian or English with language.

- Site: coop.ch
- Address: `reduck/coop.ch/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coop.ch/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coop.ch/list_deals
```

## Input

- `tab` (string, optional): A promotions section by its id from tabs. Omit for all promotions (m_1111).
- `page` (integer, optional): The page, from 1; next_page of the previous call.
- `sort` (string, optional): The site's sort orders; specialOffers puts the highest discount first.
- `language` (string, optional): The language of the shop's texts.
- `page_size` (integer, optional): Products per page, as the site offers them.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required)
- `page` (integer, optional)
- `title` (string | null, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List coop.ch promotions" do?

List the products on promotion at the online supermarket of Coop Switzerland (coop.ch), one page of 15, 30 or 60 at a time, from its page of all promotions or one of its sections (fruit and vegetables, drinks, wine, household...). Each deal gives the article number, link, name, brand, pack size, price in Swiss francs (CHF), the price before the reduction, the promotion tag as the card writes it, unit price, rating, review count, labels, picture, and whether it can be ordered online. A promotion that starts at several pieces ("30% ab 2") shows the price of one piece and no earlier price: list_price is then null; a few promotions are extra loyalty points or a permanent low price ("Superpreis"). Returns the sections in tabs: pass a tab's id to read it. Pass next_page back as page; it is null on the last page. A section with no promotion today returns an empty list. Texts are in German, or in French, Italian or English with language.

### How do I automatically list coop.ch promotions on coop.ch?

Ask an AI agent connected to Reduck to run reduck/coop.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.ch/list_deals

### Is there a coop.ch API to list coop.ch promotions?

You do not need one. "List coop.ch promotions" drives the real coop.ch pages in a browser, so it works whether or not coop.ch offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, language, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, next_page, total_results.

### Do I need to be logged in to coop.ch?

No. It only uses pages of coop.ch that are reachable without signing in.

### Does it change anything on coop.ch, or only read data?

It only reads. It looks things up on coop.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coop.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.ch/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coop.ch/list_deals
