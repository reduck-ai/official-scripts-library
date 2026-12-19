# List Advance Auto Parts deals

Automatically list Advance Auto Parts deals on advanceautoparts.com. List the products of the Advance Auto Parts (advanceautoparts.com) Clearance Sale, the deals place its home page links to, one page of 18 at a time in the order the site shows them: for each product its id, link, name with brand, pictures, clearance price, the price before the sale and the percent off in US dollars, the home delivery stock line, rating and review count, with the total count, the number of pages and the filters the site shows. Returns the deals tabs in tabs; pass one id back as tab. A page past the last one is refused with an error. Prices are the site's prices for a visitor with no store chosen.

- Site: advanceautoparts.com
- Address: `reduck/advanceautoparts.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/advanceautoparts.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/list_deals
```

## Input

- `tab` (string, optional): The deals tab, by its id from tabs: clearance for the Clearance Sale.
- `page` (integer, optional): Result page, 18 products each. total_pages in the result says how far the site goes.

## Output

- `tab` (string, required): The tab read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required): The products of the deals page, in the order it shows them. on_sale and regular_price say which are below their regular price.
- `total_results` (integer, required)
- `facets` (array, optional)
- `category` (object | null, optional)
- `currency` (string, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `searched_phrase` (string | null, optional)

## FAQ

### What does "List Advance Auto Parts deals" do?

List the products of the Advance Auto Parts (advanceautoparts.com) Clearance Sale, the deals place its home page links to, one page of 18 at a time in the order the site shows them: for each product its id, link, name with brand, pictures, clearance price, the price before the sale and the percent off in US dollars, the home delivery stock line, rating and review count, with the total count, the number of pages and the filters the site shows. Returns the deals tabs in tabs; pass one id back as tab. A page past the last one is refused with an error. Prices are the site's prices for a visitor with no store chosen.

### How do I automatically list Advance Auto Parts deals on advanceautoparts.com?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/list_deals

### Is there a advanceautoparts.com API to list Advance Auto Parts deals?

You do not need one. "List Advance Auto Parts deals" drives the real advanceautoparts.com pages in a browser, so it works whether or not advanceautoparts.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, facets, category, currency, total_pages, has_next_page, total_results, searched_phrase.

### Do I need to be logged in to advanceautoparts.com?

No. It only uses pages of advanceautoparts.com that are reachable without signing in.

### Does it change anything on advanceautoparts.com, or only read data?

It only reads. It looks things up on advanceautoparts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/advanceautoparts.com/list_deals
