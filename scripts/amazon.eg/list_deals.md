# List Amazon.eg deals

Automatically list Amazon.eg deals on amazon.eg. List the deals on Amazon.eg's deals page (Egypt, Today's Deals), one page of 30 at a time: each deal's ASIN, name, URL, images, deal price and list price with their labels as Amazon writes them and the currency the page shows, the discount badge, the deal label as Amazon writes it (for example "Limited time deal") and its end time, deal id, type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL) and state, percent claimed for lightning deals, rating, review count and brand. A deal card shows no stock or delivery line: availability, delivery and shipping_price are null, and Get Amazon.eg product gives them. Optional: a tab of the page (Electronics, Ends Tonight, Lowest Price in 30 Days...) by the id from tabs, refinements as group:value taken from refinements, a discount range in percent and a price range, when the page offers them. Returns the store's tabs and the refinements available for this view. Pass next_cursor back as cursor for the next page; it is null when the page is empty. A filter the page does not offer is refused, not ignored. Tabs change with Amazon's events. A product without a deal of its own can appear in the grid; its deal fields are null. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

- Site: amazon.eg
- Address: `reduck/amazon.eg/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.eg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.eg/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs. Omit for the page's default view.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (number, optional): Maximum deal price, in Egyptian pounds, when the page offers a price filter.
- `minPrice` (number, optional): Minimum deal price, in Egyptian pounds, when the page offers a price filter.
- `maxDiscount` (integer, optional): Maximum discount in percent, when the page offers a discount filter.
- `minDiscount` (integer, optional): Minimum discount in percent, when the page offers a discount filter.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call.

## Output

- `url` (string, required): The deals page read.
- `tabs` (array, required): The tabs of the deals page.
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next page. Null when the page is empty.
- `refinements` (array, required): The filters the page offers for this view.
- `tab` (string | null, optional): The tab read, null for the page's default view.

## FAQ

### What does "List Amazon.eg deals" do?

List the deals on Amazon.eg's deals page (Egypt, Today's Deals), one page of 30 at a time: each deal's ASIN, name, URL, images, deal price and list price with their labels as Amazon writes them and the currency the page shows, the discount badge, the deal label as Amazon writes it (for example "Limited time deal") and its end time, deal id, type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL) and state, percent claimed for lightning deals, rating, review count and brand. A deal card shows no stock or delivery line: availability, delivery and shipping_price are null, and Get Amazon.eg product gives them. Optional: a tab of the page (Electronics, Ends Tonight, Lowest Price in 30 Days...) by the id from tabs, refinements as group:value taken from refinements, a discount range in percent and a price range, when the page offers them. Returns the store's tabs and the refinements available for this view. Pass next_cursor back as cursor for the next page; it is null when the page is empty. A filter the page does not offer is refused, not ignored. Tabs change with Amazon's events. A product without a deal of its own can appear in the grid; its deal fields are null. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically list Amazon.eg deals on amazon.eg?

Ask an AI agent connected to Reduck to run reduck/amazon.eg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.eg/list_deals

### Is there a amazon.eg API to list Amazon.eg deals?

You do not need one. "List Amazon.eg deals" drives the real amazon.eg pages in a browser, so it works whether or not amazon.eg offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, maxPrice, minPrice, maxDiscount, minDiscount, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements.

### Do I need to be logged in to amazon.eg?

No. It only uses pages of amazon.eg that are reachable without signing in.

### Does it change anything on amazon.eg, or only read data?

It only reads. It looks things up on amazon.eg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.eg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.eg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.eg/list_deals
