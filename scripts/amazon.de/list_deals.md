# List Amazon.de deals

Automatically list Amazon.de deals on amazon.de. List the deals on the Amazon.de deals page, 30 at a time, with deal price, list price, discount and end time.

- Site: amazon.de
- Address: `reduck/amazon.de/list_deals`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Use it to watch Amazon.de offers, for example during Black Friday. Each deal comes with its product id, title, link, deal type, rating and brand, and the percent claimed for lightning deals. You can filter by tab, refinement, discount and price when the page offers them. A filter the page does not offer is refused. Tabs and filters change with Amazon events. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.de/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs. Omit for the page's default view.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `zipCode` (string, optional): German postcode prices and availability are shown for. Default 10115.
- `maxPrice` (number, optional): Maximum deal price, in euros. Amazon offers this filter only while the page shows prices in the store's own currency; otherwise the run is refused and names the filters the page offers.
- `minPrice` (number, optional): Minimum deal price, in euros. Amazon offers this filter only while the page shows prices in the store's own currency; otherwise the run is refused and names the filters the page offers.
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

### What does "List Amazon.de deals" do?

List the deals on Amazon.de's deals page (Angebote, Black Friday), one page of 30 at a time: each deal's ASIN, name, URL, images, deal price and list price with their labels as Amazon writes them and the currency the page shows, the discount badge, the deal label as Amazon writes it (for example "Befristetes Angebot", or a countdown) and its end time, deal id, type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL) and state, percent claimed for lightning deals, rating, review count and brand. A deal card shows no stock or delivery line: availability, delivery and shipping_price are null, and Get Amazon.de product gives them. Optional: a tab of the page by the id from tabs, refinements as group:value taken from refinements, a discount range in percent and a price range, when the page offers them. Returns the store's tabs and the refinements available for this view. Pass next_cursor back as cursor for the next page; it is null when the page is empty. A filter the page does not offer is refused, not ignored. Tabs and filters change with Amazon's events. A product without a deal of its own can appear in the grid; its deal fields are null. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically list Amazon.de deals on amazon.de?

Ask an AI agent connected to Reduck to run reduck/amazon.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.de/list_deals

### Is there a amazon.de API to list Amazon.de deals?

You do not need one. "List Amazon.de deals" drives the real amazon.de pages in a browser, so it works whether or not amazon.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, zipCode, maxPrice, minPrice, maxDiscount, minDiscount, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements.

### Do I need to be logged in to amazon.de?

No. It only uses pages of amazon.de that are reachable without signing in.

### Does it change anything on amazon.de, or only read data?

It only reads. It looks things up on amazon.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.de/list_deals
