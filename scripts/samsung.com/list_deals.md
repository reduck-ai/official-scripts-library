# List Samsung deals

Automatically list Samsung deals on samsung.com. List the deal products of the offers page of the Samsung store of the US, France or Germany, one tab of its product section at a time (New & Featured by default): each with its model code, name, link, image, sale price and the regular price before the discount, saving, currency, stock status, badge (for example Cyber Week Deal), rating and review count. tabs lists the tabs the page offers (Galaxy S Series, OLED TV, Washers...), with the id to pass as tab; offers lists the offer cards of the page (name, description, link, image). Tabs change with Samsung's campaigns: a tab with no product today returns an empty list, and an id the page does not offer fails with an error that lists the ones it does. When Samsung refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: samsung.com
- Address: `reduck/samsung.com/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/samsung.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/samsung.com/list_deals
```

## Input

- `tab` (string, optional): Id of the tab of the product section to read, from tabs of an earlier run, for example "category2-tab0". Omit for the first tab (New & Featured).
- `country` (string, optional): The Samsung store: us (US dollars), fr or de (euros).

## Output

- `tab` (string, required): Id of the tab read.
- `url` (string, required): The offers page read.
- `tabs` (array, required): The tabs of the page's product section. Their ids differ from one country to another.
- `deals` (array, required): The products of the tab read, in the page's order.
- `offers` (array, required): Every offer card of the page, tab by tab, in the page's order.
- `country` (string, required): The store read: us, fr or de.

## FAQ

### What does "List Samsung deals" do?

List the deal products of the offers page of the Samsung store of the US, France or Germany, one tab of its product section at a time (New & Featured by default): each with its model code, name, link, image, sale price and the regular price before the discount, saving, currency, stock status, badge (for example Cyber Week Deal), rating and review count. tabs lists the tabs the page offers (Galaxy S Series, OLED TV, Washers...), with the id to pass as tab; offers lists the offer cards of the page (name, description, link, image). Tabs change with Samsung's campaigns: a tab with no product today returns an empty list, and an id the page does not offer fails with an error that lists the ones it does. When Samsung refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Samsung deals on samsung.com?

Ask an AI agent connected to Reduck to run reduck/samsung.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/list_deals

### Is there a samsung.com API to list Samsung deals?

You do not need one. "List Samsung deals" drives the real samsung.com pages in a browser, so it works whether or not samsung.com offers an API for this.

### What information do I need to provide?

Optional: tab, country.

### What does it return?

It returns tab, url, tabs, deals, offers, country.

### Do I need to be logged in to samsung.com?

No. It only uses pages of samsung.com that are reachable without signing in.

### Does it change anything on samsung.com, or only read data?

It only reads. It looks things up on samsung.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/samsung.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/samsung.com/list_deals
