# List Currys deals

Automatically list Currys deals on currys.co.uk. List the products of Currys's deals page (Epic Deals, currys.co.uk), one page at a time: product number, name, link, brand, barcode number, price and price before the reduction in pounds sterling, the saving as the card writes it (for example "Save £200.00"), rating, review count, image, the card's delivery and store collection lines, stock status, category path and a flag for paid placements, plus the total count and has_next_page. Returns the page's tabs (All deals, Large appliances, Computing...), each with the id to pass back as tab to list that tab only; without tab, it lists All deals. Takes the site's sort orders and page sizes. When Currys refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: currys.co.uk
- Address: `reduck/currys.co.uk/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/currys.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/currys.co.uk/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs (for example large-appliances-epic-deals). Omit for All deals.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (best match, the default), price_asc, price_desc, rating (customer rating), newest.
- `page_size` (integer, optional): Products a page, as the site offers: 20, 30 or 50.

## Output

- `tab` (string, required): The id of the tab listed.
- `url` (string, required): The page that gave the deals.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required): The products of this page in the site's order, paid placements included and marked. Empty when the tab holds none.
- `currency` (string, required): The currency of prices: GBP.
- `page_count` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `title` (string | null, optional): The heading of the page.

## FAQ

### What does "List Currys deals" do?

List the products of Currys's deals page (Epic Deals, currys.co.uk), one page at a time: product number, name, link, brand, barcode number, price and price before the reduction in pounds sterling, the saving as the card writes it (for example "Save £200.00"), rating, review count, image, the card's delivery and store collection lines, stock status, category path and a flag for paid placements, plus the total count and has_next_page. Returns the page's tabs (All deals, Large appliances, Computing...), each with the id to pass back as tab to list that tab only; without tab, it lists All deals. Takes the site's sort orders and page sizes. When Currys refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Currys deals on currys.co.uk?

Ask an AI agent connected to Reduck to run reduck/currys.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.co.uk/list_deals

### Is there a currys.co.uk API to list Currys deals?

You do not need one. "List Currys deals" drives the real currys.co.uk pages in a browser, so it works whether or not currys.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to currys.co.uk?

No. It only uses pages of currys.co.uk that are reachable without signing in.

### Does it change anything on currys.co.uk, or only read data?

It only reads. It looks things up on currys.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/currys.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/currys.co.uk/list_deals
