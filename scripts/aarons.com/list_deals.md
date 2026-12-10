# List Aaron's deals

Automatically list Aaron's deals on aarons.com. List the products on an Aaron's (rent-to-own) deals page, 24 per page: each product's SKU, title, brand, category, URL, picture, the deal badge (for example UP TO 40% OFF) and sale label, the weekly lease price and the weekly price before the discount with its term (Own it in 104 weeks), the monthly lease price and the monthly price before the discount with its term, rating and review count. Without tab it reads the Sale page. Returns the deals pages the shop links to (Sale, Clearance, category sales, seasonal events) as tabs with their ids, the number of products the page lists (in stock) and the larger count its header states (out of stock included), and whether a next page exists. A deals page whose products are all out of stock returns deals empty. Prices are lease payments as the site shows them, not purchase prices; Aaron's shows them only to a browser with a delivery location (store) set, so on a fresh browser the price fields come back null.

- Site: aarons.com
- Address: `reduck/aarons.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/list_deals
```

## Input

- `tab` (string, optional): Which deals page to read, by its id from tabs (for example sale, clearance, electronics/electronics-sale).
- `page` (integer, optional): Page of the list, 24 products a page, 1 for the first.

## Output

- `tab` (string, required): Id of the deals page read.
- `url` (string, required): The page read.
- `page` (integer, required): Page number read.
- `tabs` (array, required): The deals pages the shop links to.
- `deals` (array, required): The products of the page, in page order.
- `has_next_page` (boolean, required): True when the page links to more products after this one.
- `total_results` (integer | null, optional): The number of products the page lists, in stock, as the count under the grid states (e.g. 114 Products); 0 when the page lists none.
- `stated_results` (integer | null, optional): The product count in the page header (e.g. 510 Products), which also counts products out of stock that the page does not list.

## FAQ

### What does "List Aaron's deals" do?

List the products on an Aaron's (rent-to-own) deals page, 24 per page: each product's SKU, title, brand, category, URL, picture, the deal badge (for example UP TO 40% OFF) and sale label, the weekly lease price and the weekly price before the discount with its term (Own it in 104 weeks), the monthly lease price and the monthly price before the discount with its term, rating and review count. Without tab it reads the Sale page. Returns the deals pages the shop links to (Sale, Clearance, category sales, seasonal events) as tabs with their ids, the number of products the page lists (in stock) and the larger count its header states (out of stock included), and whether a next page exists. A deals page whose products are all out of stock returns deals empty. Prices are lease payments as the site shows them, not purchase prices; Aaron's shows them only to a browser with a delivery location (store) set, so on a fresh browser the price fields come back null.

### How do I automatically list Aaron's deals on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/list_deals

### Is there a aarons.com API to list Aaron's deals?

You do not need one. "List Aaron's deals" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results, stated_results.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It only reads. It looks things up on aarons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/list_deals
