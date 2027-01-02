# List CVS deals

Automatically list CVS deals on cvs.com. List the CVS (cvs.com, US) shop products on sale for a search, as the search page's On Sale filter shows them, one page of about 20 products at a time: each deal's id, name, link, brand, price, regular price, unit price, deal text (e.g. "Buy 1, Get 1 50% Off"), rating, review count, image and number of variants. Also gives the tabs: the On Sale options the site offers for that search (All Deals, each Buy 1 Get 1 offer, each sale price) with their counts; pass one as tab to read only its products. Without tab, All Deals. A search with no product on sale gives an empty deals list.

- Site: cvs.com
- Address: `reduck/cvs.com/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cvs.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cvs.com/list_deals
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box, e.g. "toothpaste".
- `tab` (string, optional): One On Sale option, as the id of an entry of tabs, e.g. "Buy 1, Get 1 50% Off". Default: All Deals.
- `page` (integer, optional): The results page to return, from 1. Each page has about 20 products.

## Output

- `tab` (string, required): The On Sale option read.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `query` (string, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products on sale for the search and tab, on all pages.

## FAQ

### What does "List CVS deals" do?

List the CVS (cvs.com, US) shop products on sale for a search, as the search page's On Sale filter shows them, one page of about 20 products at a time: each deal's id, name, link, brand, price, regular price, unit price, deal text (e.g. "Buy 1, Get 1 50% Off"), rating, review count, image and number of variants. Also gives the tabs: the On Sale options the site offers for that search (All Deals, each Buy 1 Get 1 offer, each sale price) with their counts; pass one as tab to read only its products. Without tab, All Deals. A search with no product on sale gives an empty deals list.

### How do I automatically list CVS deals on cvs.com?

Ask an AI agent connected to Reduck to run reduck/cvs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/list_deals

### Is there a cvs.com API to list CVS deals?

You do not need one. "List CVS deals" drives the real cvs.com pages in a browser, so it works whether or not cvs.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to cvs.com?

No. It only uses pages of cvs.com that are reachable without signing in.

### Does it change anything on cvs.com, or only read data?

It only reads. It looks things up on cvs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cvs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cvs.com/list_deals
