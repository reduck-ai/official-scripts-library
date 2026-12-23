# List incehesap.com deals

Automatically list incehesap.com deals on incehesap.com. List the products of incehesap.com's deals page ("Haftanın Fırsat Ürünleri", the Turkish electronics shop's weekly deals), with the page's sort order: each product's id, name, URL, deal price in Turkish lira, picture, labels (for example "Günün Fırsatı"), installment line, rating, review count and whether it is in stock. The page shows no price before the discount, so list_price is null. Returns the deals tabs found (one today) and an empty list when the page holds no deal.

- Site: incehesap.com
- Address: `reduck/incehesap.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/incehesap.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/incehesap.com/list_deals
```

## Input

- `tab` (string, optional): A deals tab by its id from tabs. Omit for the weekly deals page (firsatlar).
- `sort` (string, optional): Sort order: akilli (smart, the default), ucuz (lowest price), pahali (highest price), satilan (best sellers), gezilen (most viewed), yeni (newest).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)

## FAQ

### What does "List incehesap.com deals" do?

List the products of incehesap.com's deals page ("Haftanın Fırsat Ürünleri", the Turkish electronics shop's weekly deals), with the page's sort order: each product's id, name, URL, deal price in Turkish lira, picture, labels (for example "Günün Fırsatı"), installment line, rating, review count and whether it is in stock. The page shows no price before the discount, so list_price is null. Returns the deals tabs found (one today) and an empty list when the page holds no deal.

### How do I automatically list incehesap.com deals on incehesap.com?

Ask an AI agent connected to Reduck to run reduck/incehesap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/incehesap.com/list_deals

### Is there a incehesap.com API to list incehesap.com deals?

You do not need one. "List incehesap.com deals" drives the real incehesap.com pages in a browser, so it works whether or not incehesap.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to incehesap.com?

No. It only uses pages of incehesap.com that are reachable without signing in.

### Does it change anything on incehesap.com, or only read data?

It only reads. It looks things up on incehesap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/incehesap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/incehesap.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/incehesap.com/list_deals
