# List Nintendo store deals

Automatically list Nintendo store deals on nintendo.com. List the products on sale in the US Nintendo store (nintendo.com/us, Sales & deals), 40 at a time: each one's name, URL, price and regular price in US dollars, percent off, the end of the sale, picture, availability label, category, platform, release date and publisher. Pass a tab id from tabs to read one themed tab of the page (Best sellers, a publisher's sale), which gives all its products at once; a themed tab can hold products that are not reduced, whose regular price is then null. Tabs change with Nintendo's sales. Nintendo shows no ratings, reviews or delivery prices in these lists: those fields are null. When Nintendo refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: nintendo.com
- Address: `reduck/nintendo.com/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nintendo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nintendo.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the Sales & deals page, by its id from tabs (for example best-sellers). Omit, or pass all, for All deals.
- `page` (integer, optional): Page of 40 deals, for All deals. A themed tab gives all its products on page 1.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): The count of deals in this tab.
- `currency` (string, optional)

## FAQ

### What does "List Nintendo store deals" do?

List the products on sale in the US Nintendo store (nintendo.com/us, Sales & deals), 40 at a time: each one's name, URL, price and regular price in US dollars, percent off, the end of the sale, picture, availability label, category, platform, release date and publisher. Pass a tab id from tabs to read one themed tab of the page (Best sellers, a publisher's sale), which gives all its products at once; a themed tab can hold products that are not reduced, whose regular price is then null. Tabs change with Nintendo's sales. Nintendo shows no ratings, reviews or delivery prices in these lists: those fields are null. When Nintendo refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list Nintendo store deals on nintendo.com?

Ask an AI agent connected to Reduck to run reduck/nintendo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nintendo.com/list_deals

### Is there a nintendo.com API to list Nintendo store deals?

You do not need one. "List Nintendo store deals" drives the real nintendo.com pages in a browser, so it works whether or not nintendo.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to nintendo.com?

No. It only uses pages of nintendo.com that are reachable without signing in.

### Does it change anything on nintendo.com, or only read data?

It only reads. It looks things up on nintendo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nintendo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nintendo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nintendo.com/list_deals
