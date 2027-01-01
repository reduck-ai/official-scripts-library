# List Amevista deals

Automatically list Amevista deals on amevista.com. List the products on the offers pages of Amevista (sunglasses, eyeglasses, ski masks), one page of up to 16 at a time: name, link, id, price and currency, picture, delivery line and number of colours. tabs lists the offers pages of the shop's menu (by category, gender, lens type and brand); pass the id of one as tab to read that page only. country picks the store of a country, Italy by default. The Italian store does not show the price before the discount in its lists, so list_price is null there; Get Amevista product gives it. Other stores, such as Germany or the United States, show it in the list too. deals is empty when a page has no offer, and past the last page.

- Site: amevista.com
- Address: `reduck/amevista.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amevista.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amevista.com/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs of the same country, for example offerte/ray-ban. Omit for all the offers.
- `page` (integer, optional): Page of the list, 16 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: p.sort_order:ASC (popularity), p.price:ASC (cheapest first), p.price:DESC (most expensive first), p.date_added:DESC (newest). Omit for the shop's default.
- `country` (string, optional): Country code of the store to read and to deliver to (IT, FR, DE, GB, US), from the countries of Amevista's own picker. Default IT.
- `price_max` (integer, optional): Highest price, in the store's currency.
- `price_min` (integer, optional): Lowest price, in the store's currency.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required)
- `currency` (string | null, required)
- `ships_to` (string | null, required)
- `empty_reason` (string | null, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Amevista deals" do?

List the products on the offers pages of Amevista (sunglasses, eyeglasses, ski masks), one page of up to 16 at a time: name, link, id, price and currency, picture, delivery line and number of colours. tabs lists the offers pages of the shop's menu (by category, gender, lens type and brand); pass the id of one as tab to read that page only. country picks the store of a country, Italy by default. The Italian store does not show the price before the discount in its lists, so list_price is null there; Get Amevista product gives it. Other stores, such as Germany or the United States, show it in the list too. deals is empty when a page has no offer, and past the last page.

### How do I automatically list Amevista deals on amevista.com?

Ask an AI agent connected to Reduck to run reduck/amevista.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amevista.com/list_deals

### Is there a amevista.com API to list Amevista deals?

You do not need one. "List Amevista deals" drives the real amevista.com pages in a browser, so it works whether or not amevista.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, country, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, ships_to, empty_reason, has_next_page.

### Do I need to be logged in to amevista.com?

No. It only uses pages of amevista.com that are reachable without signing in.

### Does it change anything on amevista.com, or only read data?

It only reads. It looks things up on amevista.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amevista.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amevista.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amevista.com/list_deals
