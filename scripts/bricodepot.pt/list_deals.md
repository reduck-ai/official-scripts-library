# List Brico Depôt Portugal deals

Automatically list Brico Depôt Portugal deals on bricodepot.pt. List the products of one promotions page of Brico Depôt Portugal (bricodepot.pt), 60 at a time, as the site lists them. Returns in tabs the promotions pages that the site links from its promotions page and its menu (the offers of the month, the outlet, the promotions of each department); pass an id back as tab, or leave it out to read the first one, the offers of the month. Each deal has its sku, name, link, price and regular price in euros, saving line, labels, picture, seller, and its store pickup or free delivery line. The site also puts products in its promotions pages without a price before a discount: their list_price and saving_text are null. For tiles, floors and packs, price is what one box or pack costs, and unit_price is the price per m² or piece that the site shows with it. A promotions page with no product today returns an empty list. Stop paging when has_next_page is false. The site shows no ratings, so rating is null.

- Site: bricodepot.pt
- Address: `reduck/bricodepot.pt/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricodepot.pt/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/list_deals
```

## Input

- `tab` (string, optional): A promotions page, by its id from tabs, for example "ferramentas/promocoes" or "outlet". Omit for the first one.
- `page` (integer, optional): Page of the promotions page's products, 60 per page. Stop when has_next_page is false.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null past the last page, where the site gives no count.

## FAQ

### What does "List Brico Depôt Portugal deals" do?

List the products of one promotions page of Brico Depôt Portugal (bricodepot.pt), 60 at a time, as the site lists them. Returns in tabs the promotions pages that the site links from its promotions page and its menu (the offers of the month, the outlet, the promotions of each department); pass an id back as tab, or leave it out to read the first one, the offers of the month. Each deal has its sku, name, link, price and regular price in euros, saving line, labels, picture, seller, and its store pickup or free delivery line. The site also puts products in its promotions pages without a price before a discount: their list_price and saving_text are null. For tiles, floors and packs, price is what one box or pack costs, and unit_price is the price per m² or piece that the site shows with it. A promotions page with no product today returns an empty list. Stop paging when has_next_page is false. The site shows no ratings, so rating is null.

### How do I automatically list Brico Depôt Portugal deals on bricodepot.pt?

Ask an AI agent connected to Reduck to run reduck/bricodepot.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/list_deals

### Is there a bricodepot.pt API to list Brico Depôt Portugal deals?

You do not need one. "List Brico Depôt Portugal deals" drives the real bricodepot.pt pages in a browser, so it works whether or not bricodepot.pt offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to bricodepot.pt?

No. It only uses pages of bricodepot.pt that are reachable without signing in.

### Does it change anything on bricodepot.pt, or only read data?

It only reads. It looks things up on bricodepot.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricodepot.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricodepot.pt/list_deals
