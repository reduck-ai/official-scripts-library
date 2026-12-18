# List DICK'S deals

Automatically list DICK'S deals on dickssportinggoods.com. List the products on DICK'S Sporting Goods' deals pages (This Week's Deals, Clearance and their sections), one page at a time in the site's order: product id, name, brand, link, picture, sale price and regular price in US dollars, discount, rating, review count, badge and colors. Without a tab it reads This Week's Deals. Returns the deals tabs the site offers, the sections of the tab read, the total count and has_next_page. A tab with no deal today returns an empty list.

- Site: dickssportinggoods.com
- Address: `reduck/dickssportinggoods.com/list_deals`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dickssportinggoods.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/list_deals
```

## Input

- `tab` (string, optional): A deals tab or section, by its id from tabs or sections (for example 12301_257552 for Clearance). Omit for This Week's Deals.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (any, optional): The site's sort orders; a deals page opens on top_sellers.
- `page_size` (any, optional): Products per page, as the site offers.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The site's deals pages; pass an id back as tab.
- `deals` (array, required)
- `sections` (array, required): The sections of the tab read (Men's, Women's, $25 or Less…), with their product count; pass an id back as tab.
- `page_size` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `tab_name` (string | null, optional)

## FAQ

### What does "List DICK'S deals" do?

List the products on DICK'S Sporting Goods' deals pages (This Week's Deals, Clearance and their sections), one page at a time in the site's order: product id, name, brand, link, picture, sale price and regular price in US dollars, discount, rating, review count, badge and colors. Without a tab it reads This Week's Deals. Returns the deals tabs the site offers, the sections of the tab read, the total count and has_next_page. A tab with no deal today returns an empty list.

### How do I automatically list DICK'S deals on dickssportinggoods.com?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/list_deals

### Is there a dickssportinggoods.com API to list DICK'S deals?

You do not need one. "List DICK'S deals" drives the real dickssportinggoods.com pages in a browser, so it works whether or not dickssportinggoods.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, page_size.

### What does it return?

It returns tab, page, tabs, deals, sections, tab_name, page_size, has_next_page, total_results.

### Do I need to be logged in to dickssportinggoods.com?

No. It only uses pages of dickssportinggoods.com that are reachable without signing in.

### Does it change anything on dickssportinggoods.com, or only read data?

It only reads. It looks things up on dickssportinggoods.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dickssportinggoods.com/list_deals
