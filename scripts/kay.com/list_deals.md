# List Kay Jewelers deals

Automatically list Kay Jewelers deals on kay.com. The deals of kay.com (Kay Jewelers, US store, prices in USD): the sale, clearance and pre-owned pages of the site's Holiday Deals menu in tabs (an id and the menu's label), and one page of the products of one of them, as the page lists them: each with its id, URL, name, price, price before discount and discount (null when the card shows none), pictures, specials such as Holiday Deal or Closeout, the delivery promise of its card, rating and review count. Without tab, it reads the first page of the menu. Pass next_page back as page for the next page; it is null on the last page. A deals page with no product today returns an empty list.

- Site: kay.com
- Address: `reduck/kay.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kay.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kay.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs (for example 9000000388, All Clearance & Closeout Jewelry). Omit for the first page of the menu.
- `page` (integer, optional): Page of products, from 1.
- `limit` (integer, optional): Products per page.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `url` (string | null, optional)
- `currency` (string, optional)
- `next_page` (integer | null, optional)
- `tab_label` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Kay Jewelers deals" do?

The deals of kay.com (Kay Jewelers, US store, prices in USD): the sale, clearance and pre-owned pages of the site's Holiday Deals menu in tabs (an id and the menu's label), and one page of the products of one of them, as the page lists them: each with its id, URL, name, price, price before discount and discount (null when the card shows none), pictures, specials such as Holiday Deal or Closeout, the delivery promise of its card, rating and review count. Without tab, it reads the first page of the menu. Pass next_page back as page for the next page; it is null on the last page. A deals page with no product today returns an empty list.

### How do I automatically list Kay Jewelers deals on kay.com?

Ask an AI agent connected to Reduck to run reduck/kay.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kay.com/list_deals

### Is there a kay.com API to list Kay Jewelers deals?

You do not need one. "List Kay Jewelers deals" drives the real kay.com pages in a browser, so it works whether or not kay.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit.

### What does it return?

It returns tab, url, tabs, deals, currency, next_page, tab_label, total_results.

### Do I need to be logged in to kay.com?

No. It only uses pages of kay.com that are reachable without signing in.

### Does it change anything on kay.com, or only read data?

It only reads. It looks things up on kay.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kay.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kay.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kay.com/list_deals
