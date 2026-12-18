# List Trendyol flash deals

Automatically list Trendyol flash deals on trendyol.com. List the products of Trendyol Turkey's flash deals page (Flaş Ürünler, trendyol.com), 36 a page: each deal's product id, name, brand, URL, images, price and list price in Turkish lira, the deal label and badge Trendyol shows, rating, review count, seller id and free shipping. Returns the page's tab in tabs and the total count. Prices are in Turkish lira from the Turkish storefront, whatever the country of the browser. has_next_page is false on the last page. Sponsored products are included and marked. When Trendyol refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: trendyol.com
- Address: `reduck/trendyol.com/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trendyol.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trendyol.com/list_deals
```

## Input

- `tab` (string, optional): The deals place to read, by its id from tabs: flas-urunler, the flash deals page of the day.
- `page` (integer, optional): Result page, 36 deals a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string, optional): TRY.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Trendyol flash deals" do?

List the products of Trendyol Turkey's flash deals page (Flaş Ürünler, trendyol.com), 36 a page: each deal's product id, name, brand, URL, images, price and list price in Turkish lira, the deal label and badge Trendyol shows, rating, review count, seller id and free shipping. Returns the page's tab in tabs and the total count. Prices are in Turkish lira from the Turkish storefront, whatever the country of the browser. has_next_page is false on the last page. Sponsored products are included and marked. When Trendyol refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list Trendyol flash deals on trendyol.com?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/list_deals

### Is there a trendyol.com API to list Trendyol flash deals?

You do not need one. "List Trendyol flash deals" drives the real trendyol.com pages in a browser, so it works whether or not trendyol.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to trendyol.com?

No. It only uses pages of trendyol.com that are reachable without signing in.

### Does it change anything on trendyol.com, or only read data?

It only reads. It looks things up on trendyol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trendyol.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trendyol.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trendyol.com/list_deals
