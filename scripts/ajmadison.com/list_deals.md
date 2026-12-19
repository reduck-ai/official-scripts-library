# List AJ Madison deals

Automatically list AJ Madison deals on ajmadison.com. List the reduced products of ajmadison.com (US appliance store): by default its Appliance Deals page, or another deals or sale page of the site given by its id in tab (the ids come back in tabs, read from the site's own links, such as its flash sale). Returns one page of 24 deals with total_results and total_pages, each with its model number (sku, which get-product takes), name, brand, price, the struck-through price before savings, the savings line, pictures, rating, stock badge and free delivery line. A deals page with no product returns deals empty. When AJ Madison refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ajmadison.com
- Address: `reduck/ajmadison.com/list_deals`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajmadison.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs. Default: appliance-deals, the site's Appliance Deals page.
- `page` (integer, optional): Result page, 24 deals a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `title` (string | null, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List AJ Madison deals" do?

List the reduced products of ajmadison.com (US appliance store): by default its Appliance Deals page, or another deals or sale page of the site given by its id in tab (the ids come back in tabs, read from the site's own links, such as its flash sale). Returns one page of 24 deals with total_results and total_pages, each with its model number (sku, which get-product takes), name, brand, price, the struck-through price before savings, the savings line, pictures, rating, stock badge and free delivery line. A deals page with no product returns deals empty. When AJ Madison refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list AJ Madison deals on ajmadison.com?

Ask an AI agent connected to Reduck to run reduck/ajmadison.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/list_deals

### Is there a ajmadison.com API to list AJ Madison deals?

You do not need one. "List AJ Madison deals" drives the real ajmadison.com pages in a browser, so it works whether or not ajmadison.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, total_pages, total_results.

### Do I need to be logged in to ajmadison.com?

No. It only uses pages of ajmadison.com that are reachable without signing in.

### Does it change anything on ajmadison.com, or only read data?

It only reads. It looks things up on ajmadison.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajmadison.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajmadison.com/list_deals
