# List Lenovo deals

Automatically list Lenovo deals on lenovo.com. List the products of a Lenovo US store deals page (lenovo.com/us/en/d/deals), one page at a time: Weekly Deals by default, or another deals page by its id from tabs (Laptop Deals, ThinkPad Deals, Gaming Deals, Accessories Deals…). For each product: the product code (pass it to Get a Lenovo product), name, model name, link, price, list price and saving in US dollars, rating, review count, sales status, stock flag, the delivery line its card shows, outlet flag and image. Also gives the total number of products of the page's main list, the number of pages, whether a next page exists, and the deals pages the site's menu links to. A product without a saving of its own can appear in the list; its saving is 0.

- Site: lenovo.com
- Address: `reduck/lenovo.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lenovo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lenovo.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, for example laptops or gaming. Default: doorbusters, the Weekly Deals page the Deals menu opens.
- `page` (integer, optional): Page of the deals page's main list. Stop when has_next_page is false.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `page_count` (integer | null, required)
- `total_count` (integer | null, required): Number of products of the page's main list, all pages together.
- `has_next_page` (boolean, required)

## FAQ

### What does "List Lenovo deals" do?

List the products of a Lenovo US store deals page (lenovo.com/us/en/d/deals), one page at a time: Weekly Deals by default, or another deals page by its id from tabs (Laptop Deals, ThinkPad Deals, Gaming Deals, Accessories Deals…). For each product: the product code (pass it to Get a Lenovo product), name, model name, link, price, list price and saving in US dollars, rating, review count, sales status, stock flag, the delivery line its card shows, outlet flag and image. Also gives the total number of products of the page's main list, the number of pages, whether a next page exists, and the deals pages the site's menu links to. A product without a saving of its own can appear in the list; its saving is 0.

### How do I automatically list Lenovo deals on lenovo.com?

Ask an AI agent connected to Reduck to run reduck/lenovo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lenovo.com/list_deals

### Is there a lenovo.com API to list Lenovo deals?

You do not need one. "List Lenovo deals" drives the real lenovo.com pages in a browser, so it works whether or not lenovo.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, page_count, total_count, has_next_page.

### Do I need to be logged in to lenovo.com?

No. It only uses pages of lenovo.com that are reachable without signing in.

### Does it change anything on lenovo.com, or only read data?

It only reads. It looks things up on lenovo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lenovo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lenovo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lenovo.com/list_deals
