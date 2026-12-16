# List Skullcandy US deals

Automatically list Skullcandy US deals on skullcandy.com. List the products on sale in Skullcandy's US store (www.skullcandy.com): the sale pages its menu links (the Sale page, and the sale of headphones, earbuds, gaming and speakers). Returns the sale pages in tabs (pass one id back as tab; without it the Sale page is read), the number of products the page counts, the sort orders and filters it offers, and one page of products in page order with name, subtitle, product id, variant id, URL, price and price before the discount in USD, discount label (e.g. "-42%"), badges, colors and picture. A bundle that the page shows without a price has its prices null. A sale page with no product returns deals empty; pass page for the next page when has_next is true.

- Site: skullcandy.com
- Address: `reduck/skullcandy.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skullcandy.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/list_deals
```

## Input

- `tab` (string, optional): A sale page by its id from tabs (e.g. sale-headphones). Omit for the Sale page.
- `page` (integer, optional): 1-based page of the sale page.
- `sort` (string, optional): A sort order by its id from sorts (e.g. price-ascending). Omit for the page's default order.
- `filters` (array, optional): Filters as name=value, taken from filters of an earlier call (e.g. filter.p.m.filters.features=Active Noise Canceling). A filter the page does not offer is refused.

## Output

- `tab` (string, required): Id of the sale page read.
- `url` (string, required): The page read.
- `tabs` (array, required): The sale pages the store's menu links.
- `deals` (array, required): The products of the page, in page order.
- `sorts` (array, required)
- `total` (integer | null, required): Number of products the page counts.
- `filters` (array, required): The filters the page offers; pass name=value back in filters.
- `has_next` (boolean, required)
- `title` (string | null, optional)

## FAQ

### What does "List Skullcandy US deals" do?

List the products on sale in Skullcandy's US store (www.skullcandy.com): the sale pages its menu links (the Sale page, and the sale of headphones, earbuds, gaming and speakers). Returns the sale pages in tabs (pass one id back as tab; without it the Sale page is read), the number of products the page counts, the sort orders and filters it offers, and one page of products in page order with name, subtitle, product id, variant id, URL, price and price before the discount in USD, discount label (e.g. "-42%"), badges, colors and picture. A bundle that the page shows without a price has its prices null. A sale page with no product returns deals empty; pass page for the next page when has_next is true.

### How do I automatically list Skullcandy US deals on skullcandy.com?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/list_deals

### Is there a skullcandy.com API to list Skullcandy US deals?

You do not need one. "List Skullcandy US deals" drives the real skullcandy.com pages in a browser, so it works whether or not skullcandy.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, tabs, deals, sorts, title, total, filters, has_next.

### Do I need to be logged in to skullcandy.com?

No. It only uses pages of skullcandy.com that are reachable without signing in.

### Does it change anything on skullcandy.com, or only read data?

It only reads. It looks things up on skullcandy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skullcandy.com/list_deals
