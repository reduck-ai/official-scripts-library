# List Eudora deals

Automatically list Eudora deals on eudora.com.br. List the products of the promotions pages of eudora.com.br (Eudora's store in Brazil, its "Promoção" and "Outlet" menus), 36 a page: each product's sku, url, name, brand, price, list price (struck-through), discount label (for example "-20%"), badges, installments line, picture, rating and review count. Without a tab it reads the page of all promotions; tabs lists the promotions pages of the menu (outlet, perfume, hair, make-up…), and a tab's id is passed back as tab to read that page. Pass page for the next pages while has_next_page is true, and sort for another order. A promotions page with no product today returns an empty list.

- Site: eudora.com.br
- Address: `reduck/eudora.com.br/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eudora.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/list_deals
```

## Input

- `tab` (string, optional): A promotions page, by its id from tabs, e.g. "/promocao/perfumaria/". Omit for all promotions.
- `page` (integer, optional): Page of 36 products.
- `sort` (string, optional): Sort order: lowest price, highest price, biggest discounts, best rated, best sellers, newest. Omit for the site's default.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional): The count of products the page says it holds.

## FAQ

### What does "List Eudora deals" do?

List the products of the promotions pages of eudora.com.br (Eudora's store in Brazil, its "Promoção" and "Outlet" menus), 36 a page: each product's sku, url, name, brand, price, list price (struck-through), discount label (for example "-20%"), badges, installments line, picture, rating and review count. Without a tab it reads the page of all promotions; tabs lists the promotions pages of the menu (outlet, perfume, hair, make-up…), and a tab's id is passed back as tab to read that page. Pass page for the next pages while has_next_page is true, and sort for another order. A promotions page with no product today returns an empty list.

### How do I automatically list Eudora deals on eudora.com.br?

Ask an AI agent connected to Reduck to run reduck/eudora.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/list_deals

### Is there a eudora.com.br API to list Eudora deals?

You do not need one. "List Eudora deals" drives the real eudora.com.br pages in a browser, so it works whether or not eudora.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to eudora.com.br?

No. It only uses pages of eudora.com.br that are reachable without signing in.

### Does it change anything on eudora.com.br, or only read data?

It only reads. It looks things up on eudora.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eudora.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eudora.com.br/list_deals
