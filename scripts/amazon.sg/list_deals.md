# List Amazon.sg deals

Automatically list Amazon.sg deals on amazon.sg. List the deals on Amazon.sg's deals page (Today's Deals, Black Friday), one page of 30 at a time: each deal's ASIN, title, URL, image, deal price and list price with their labels as Amazon writes them and the currency the page shows, the discount badge, the deal label as Amazon writes it (for example "Black Friday Deal", or a countdown) and its end time, deal id, type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL) and state, percent claimed for lightning deals, rating, review count and brand. Optional: a tab of the page by the id from tabs, refinements as group:value taken from refinements, a discount range in percent and a price range, when the page offers them. Returns the store's tabs and the refinements available for this view. Pass next_cursor back as cursor for the next page; it is null when the page is empty. A filter the page does not offer is refused, not ignored. Tabs and filters change with Amazon's events. A product without a deal of its own can appear in the grid; its deal fields are null. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

- Site: amazon.sg
- Address: `reduck/amazon.sg/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.sg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.sg/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs. Omit for the page's default view.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `zipCode` (string, optional): Singapore postcode prices and availability are shown for. Default 018956.
- `maxPrice` (number, optional): Maximum deal price, in Singapore dollars. Amazon offers this filter only while the page shows prices in the store's own currency; otherwise the run is refused and names the filters the page offers.
- `minPrice` (number, optional): Minimum deal price, in Singapore dollars. Amazon offers this filter only while the page shows prices in the store's own currency; otherwise the run is refused and names the filters the page offers.
- `maxDiscount` (integer, optional): Maximum discount in percent, when the page offers a discount filter.
- `minDiscount` (integer, optional): Minimum discount in percent, when the page offers a discount filter.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call (departments, brands, reviewRating, accessType…). Values of one group are combined as the page does.

## Output

- `url` (string, required): The deals page read.
- `tabs` (array, required): The tabs of the deals page.
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next page. Null when the page is empty.
- `refinements` (array, required): The filters the page offers for this view.
- `tab` (string | null, optional): The tab read, null for the page's default view.

## FAQ

### What does "List Amazon.sg deals" do?

List the deals on Amazon.sg's deals page (Today's Deals, Black Friday), one page of 30 at a time: each deal's ASIN, title, URL, image, deal price and list price with their labels as Amazon writes them and the currency the page shows, the discount badge, the deal label as Amazon writes it (for example "Black Friday Deal", or a countdown) and its end time, deal id, type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL) and state, percent claimed for lightning deals, rating, review count and brand. Optional: a tab of the page by the id from tabs, refinements as group:value taken from refinements, a discount range in percent and a price range, when the page offers them. Returns the store's tabs and the refinements available for this view. Pass next_cursor back as cursor for the next page; it is null when the page is empty. A filter the page does not offer is refused, not ignored. Tabs and filters change with Amazon's events. A product without a deal of its own can appear in the grid; its deal fields are null. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically list Amazon.sg deals on amazon.sg?

Ask an AI agent connected to Reduck to run reduck/amazon.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sg/list_deals

### Is there a amazon.sg API to list Amazon.sg deals?

You do not need one. "List Amazon.sg deals" drives the real amazon.sg pages in a browser, so it works whether or not amazon.sg offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, zipCode, maxPrice, minPrice, maxDiscount, minDiscount, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements.

### Do I need to be logged in to amazon.sg?

No. It only uses pages of amazon.sg that are reachable without signing in.

### Does it change anything on amazon.sg, or only read data?

It only reads. It looks things up on amazon.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.sg/list_deals
