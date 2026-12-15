# List Media Expert deals

Automatically list Media Expert deals on mediaexpert.pl. List the products of a mediaexpert.pl category that are in one of the shop's promotions, one page of 30 at a time, as the category's own "Promocje" filter shows them. By default it reads the "Cena z kodem" promotion (a lower price with a promo code), whose cards show the price with the code and the price before it. Returns each product's URL, id, code, name, price in złoty, price before the code, the code and its end date, list price, lowest price of the last 30 days, pictures, availability, rating and review count, plus the promotions the category offers now in tabs (id, name, number of products): pass one id back as tab to read that promotion. Promotions change with the shop's campaigns; a promotion with no product today returns an empty list.

- Site: mediaexpert.pl
- Address: `reduck/mediaexpert.pl/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mediaexpert.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion from tabs of an earlier run on the same category. cena-z-kodem is the price with a promo code.
- `page` (integer, optional)
- `category` (string, optional): The path of a category listing of mediaexpert.pl, as in its address: /telewizory-i-rtv/telewizory, /smartfony-i-zegarki/smartfony, /agd/pralki-i-suszarki/pralki.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `category` (string, optional)
- `currency` (string, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Media Expert deals" do?

List the products of a mediaexpert.pl category that are in one of the shop's promotions, one page of 30 at a time, as the category's own "Promocje" filter shows them. By default it reads the "Cena z kodem" promotion (a lower price with a promo code), whose cards show the price with the code and the price before it. Returns each product's URL, id, code, name, price in złoty, price before the code, the code and its end date, list price, lowest price of the last 30 days, pictures, availability, rating and review count, plus the promotions the category offers now in tabs (id, name, number of products): pass one id back as tab to read that promotion. Promotions change with the shop's campaigns; a promotion with no product today returns an empty list.

### How do I automatically list Media Expert deals on mediaexpert.pl?

Ask an AI agent connected to Reduck to run reduck/mediaexpert.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/list_deals

### Is there a mediaexpert.pl API to list Media Expert deals?

You do not need one. "List Media Expert deals" drives the real mediaexpert.pl pages in a browser, so it works whether or not mediaexpert.pl offers an API for this.

### What information do I need to provide?

Optional: tab, page, category.

### What does it return?

It returns tab, url, page, tabs, deals, category, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to mediaexpert.pl?

No. It only uses pages of mediaexpert.pl that are reachable without signing in.

### Does it change anything on mediaexpert.pl, or only read data?

It only reads. It looks things up on mediaexpert.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mediaexpert.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mediaexpert.pl/list_deals
