# List Backcountry deals

Automatically list Backcountry deals on backcountry.com. List the products of a sale page of Backcountry.com (US), one page of about 42 at a time: Shop All Sale by default, or another sale page by its id from tabs (Clearance, New to Sale, Latest Price Drops, the men's, women's, kids', activity, brand and outlet sale pages of the site's Sale menu). Each deal gives its id, URL, name, brand, price range in US dollars, regular price and "up to % off", promotion label, pictures, colours, stock, rating and review count. Returns tabs, the sale pages of the menu, with their id and label. has_next_page is false on the last page. A tab that does not exist fails with cause "not_found". When Backcountry refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: backcountry.com
- Address: `reduck/backcountry.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backcountry.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backcountry.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs (for example clearance or mens-sale-clothing). Default: shop-all-sale, the page of the Sale menu.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: -relevance (Featured, the default), -rating (Highest Rated), newest (New Arrivals), price (Lowest Price), -price (Highest Price), -discount (Percent Off).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `sort` (string | null, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Backcountry deals" do?

List the products of a sale page of Backcountry.com (US), one page of about 42 at a time: Shop All Sale by default, or another sale page by its id from tabs (Clearance, New to Sale, Latest Price Drops, the men's, women's, kids', activity, brand and outlet sale pages of the site's Sale menu). Each deal gives its id, URL, name, brand, price range in US dollars, regular price and "up to % off", promotion label, pictures, colours, stock, rating and review count. Returns tabs, the sale pages of the menu, with their id and label. has_next_page is false on the last page. A tab that does not exist fails with cause "not_found". When Backcountry refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Backcountry deals on backcountry.com?

Ask an AI agent connected to Reduck to run reduck/backcountry.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backcountry.com/list_deals

### Is there a backcountry.com API to list Backcountry deals?

You do not need one. "List Backcountry deals" drives the real backcountry.com pages in a browser, so it works whether or not backcountry.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to backcountry.com?

No. It only uses pages of backcountry.com that are reachable without signing in.

### Does it change anything on backcountry.com, or only read data?

It only reads. It looks things up on backcountry.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backcountry.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backcountry.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backcountry.com/list_deals
