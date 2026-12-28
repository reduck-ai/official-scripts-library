# List O Boticário deals

Automatically list O Boticário deals on boticario.com.br. List the products of the promotions pages of boticario.com.br (O Boticário's store in Brazil, its "Promoção & Outlet" menu), 36 a page: each product's sku, url, name, brand, price, coupon (what to do to pay less: a coupon, buying several, the loyalty programme), member offer, list price (struck-through), discount label (for example "-20%"), badges, installments line, picture, rating and review count. Without a tab it reads the main promotions page; tabs lists the promotions pages of the menu (lowest price of the month, buy 2 pay 1, by category…), and a tab's id is passed back as tab to read that page. Pass page for the next pages while has_next_page is true. A page past the last one, or a promotions page with no product today, returns an empty list. A tab that does not exist ends the run with an error that says so.

- Site: boticario.com.br
- Address: `reduck/boticario.com.br/list_deals`
- Updated: 2026-12-27 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boticario.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/list_deals
```

## Input

- `tab` (string, optional): A promotions page, by its id from tabs, e.g. "/promocao/menor-preco-do-mes/". Omit for the main promotions page.
- `page` (integer, optional): Page of 36 products.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional): The count of products the page says it holds. Null when it shows none: past the last page, or on a page that shows its products in carousels.

## FAQ

### What does "List O Boticário deals" do?

List the products of the promotions pages of boticario.com.br (O Boticário's store in Brazil, its "Promoção & Outlet" menu), 36 a page: each product's sku, url, name, brand, price, coupon (what to do to pay less: a coupon, buying several, the loyalty programme), member offer, list price (struck-through), discount label (for example "-20%"), badges, installments line, picture, rating and review count. Without a tab it reads the main promotions page; tabs lists the promotions pages of the menu (lowest price of the month, buy 2 pay 1, by category…), and a tab's id is passed back as tab to read that page. Pass page for the next pages while has_next_page is true. A page past the last one, or a promotions page with no product today, returns an empty list. A tab that does not exist ends the run with an error that says so.

### How do I automatically list O Boticário deals on boticario.com.br?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/list_deals

### Is there a boticario.com.br API to list O Boticário deals?

You do not need one. "List O Boticário deals" drives the real boticario.com.br pages in a browser, so it works whether or not boticario.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to boticario.com.br?

No. It only uses pages of boticario.com.br that are reachable without signing in.

### Does it change anything on boticario.com.br, or only read data?

It only reads. It looks things up on boticario.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boticario.com.br/list_deals
