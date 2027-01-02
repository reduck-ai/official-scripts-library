# List cyfrowe.pl deals

Automatically list cyfrowe.pl deals on cyfrowe.pl. List the reduced products of cyfrowe.pl, the Polish camera and video shop: its sale (Wyprzedaż) by default, one page at a time, or another deals page by the id from tabs, which are the deal of the day (Lepsza cena) and every promotion of the shop's Promocje page, each with its dates and brands. Each deal has its product code, link, name, price in złoty without a promo code, the price before the discount, the discount label, the lowest price of the last 30 days, the promo code with the price it gives (coupon) and picture. A sale or promotion page also shows products at their usual price: only those with a price before a discount or a promo code are returned, and products_on_page counts them all, so a page can give few deals or none. The sale takes the site's sort and filters. Pass next_cursor back as cursor for the next page of the sale; it is null on the last one. These pages show no stock line, rating or delivery: Get cyfrowe.pl product gives them. Texts are in Polish.

- Site: cyfrowe.pl
- Address: `reduck/cyfrowe.pl/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cyfrowe.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs: "wyprzedaz" (the sale, the default), "lepsza-cena" (the deal of the day) or a promotion such as "p/zimowy-cashback-canon".
- `sort` (string, optional): For the sale only: relevance (the site's default), cheapest, most expensive, A to Z, Z to A, best sellers, newest.
- `cursor` (integer, optional): next_cursor of the previous page of the sale.
- `filters` (array, optional): For the sale only: filters as group:value, from filters of an earlier call, e.g. "producer:Canon".

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `products_on_page` (integer, required): Products at their usual price included.
- `ends_at` (string | null, optional): The end of the deal of the day.
- `filters` (array, optional)
- `heading` (string | null, optional)
- `total_products` (integer | null, optional): The count the sale states, products at their usual price included.

## FAQ

### What does "List cyfrowe.pl deals" do?

List the reduced products of cyfrowe.pl, the Polish camera and video shop: its sale (Wyprzedaż) by default, one page at a time, or another deals page by the id from tabs, which are the deal of the day (Lepsza cena) and every promotion of the shop's Promocje page, each with its dates and brands. Each deal has its product code, link, name, price in złoty without a promo code, the price before the discount, the discount label, the lowest price of the last 30 days, the promo code with the price it gives (coupon) and picture. A sale or promotion page also shows products at their usual price: only those with a price before a discount or a promo code are returned, and products_on_page counts them all, so a page can give few deals or none. The sale takes the site's sort and filters. Pass next_cursor back as cursor for the next page of the sale; it is null on the last one. These pages show no stock line, rating or delivery: Get cyfrowe.pl product gives them. Texts are in Polish.

### How do I automatically list cyfrowe.pl deals on cyfrowe.pl?

Ask an AI agent connected to Reduck to run reduck/cyfrowe.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/list_deals

### Is there a cyfrowe.pl API to list cyfrowe.pl deals?

You do not need one. "List cyfrowe.pl deals" drives the real cyfrowe.pl pages in a browser, so it works whether or not cyfrowe.pl offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters.

### What does it return?

It returns tab, url, tabs, deals, ends_at, filters, heading, currency, next_cursor, total_products, products_on_page.

### Do I need to be logged in to cyfrowe.pl?

No. It only uses pages of cyfrowe.pl that are reachable without signing in.

### Does it change anything on cyfrowe.pl, or only read data?

It only reads. It looks things up on cyfrowe.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cyfrowe.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cyfrowe.pl/list_deals
