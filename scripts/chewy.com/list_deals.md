# List Chewy deals

Automatically list Chewy deals on chewy.com. List the products on Chewy's (chewy.com) deals pages, one page of about 36 at a time: Today's Deals by default, or one of its sections (Dog Deals, Cat Deals, Healthcare Deals…) by the id from tabs. Each deal gives its id, name, URL, pictures, price, the struck-through list price when the card shows one, the Autoship price, the deal line (for example "Buy 3, get 4th free- mix & match"), the flag on its picture, rating, review count, brand and the card's delivery line. Returns the tabs found on the page and the total count; has_next_page says when to stop. Prices are in US dollars. When Chewy refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: chewy.com
- Address: `reduck/chewy.com/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chewy.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chewy.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, e.g. dog-deals-2733. Default: Today's Deals.
- `page` (integer, optional): Result page, about 36 deals a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `tab_name` (string | null, optional)

## FAQ

### What does "List Chewy deals" do?

List the products on Chewy's (chewy.com) deals pages, one page of about 36 at a time: Today's Deals by default, or one of its sections (Dog Deals, Cat Deals, Healthcare Deals…) by the id from tabs. Each deal gives its id, name, URL, pictures, price, the struck-through list price when the card shows one, the Autoship price, the deal line (for example "Buy 3, get 4th free- mix & match"), the flag on its picture, rating, review count, brand and the card's delivery line. Returns the tabs found on the page and the total count; has_next_page says when to stop. Prices are in US dollars. When Chewy refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Chewy deals on chewy.com?

Ask an AI agent connected to Reduck to run reduck/chewy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chewy.com/list_deals

### Is there a chewy.com API to list Chewy deals?

You do not need one. "List Chewy deals" drives the real chewy.com pages in a browser, so it works whether or not chewy.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, tab_name, has_next_page, total_results.

### Do I need to be logged in to chewy.com?

No. It only uses pages of chewy.com that are reachable without signing in.

### Does it change anything on chewy.com, or only read data?

It only reads. It looks things up on chewy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chewy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chewy.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chewy.com/list_deals
