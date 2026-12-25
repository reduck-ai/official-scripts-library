# List dm deals

Automatically list dm deals on dm.de. List the reduced products of dm Germany (dm.de, the German store): its clearance page ("Ausverkauf"), one page of 10 at a time. Each deal has its product id, barcode number, name, brand, link, image, price and price before the discount in euros, unit price text, the badges of its card, rating, review count and stock line. Optional: a sort order, a price range and refinements as key:value taken from refinements (category, brand, size, popular filters and others). Pass next_cursor back as cursor for the next page; it is null on the last one. tabs gives the deals pages of the site, each with the id that tab takes. Prices are the online shop prices dm shows a new guest with no dm store chosen. Some products listed can be sold out: availability says so. Coupons for dm account holders are not listed. Texts are in German.

- Site: dm.de
- Address: `reduck/dm.de/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dm.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dm.de/list_deals
```

## Input

- `tab` (string, optional): A deals page of the site, by its id from tabs. Omit for the clearance page.
- `sort` (string, optional): Sort order: relevance (popularity, the default), price_asc, price_desc, new, rating.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (number, optional): Maximum price in euros.
- `minPrice` (number, optional): Minimum price in euros.
- `refinements` (array, optional): Filters as key:value, exactly as the value of an option in refinements gives it, for example "brandName:ALANA", or "popularFacet:Lieferbar" for the products dm can deliver now. Different keys all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages of the site.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `total_results` (integer, required): Number of reduced products that match.

## FAQ

### What does "List dm deals" do?

List the reduced products of dm Germany (dm.de, the German store): its clearance page ("Ausverkauf"), one page of 10 at a time. Each deal has its product id, barcode number, name, brand, link, image, price and price before the discount in euros, unit price text, the badges of its card, rating, review count and stock line. Optional: a sort order, a price range and refinements as key:value taken from refinements (category, brand, size, popular filters and others). Pass next_cursor back as cursor for the next page; it is null on the last one. tabs gives the deals pages of the site, each with the id that tab takes. Prices are the online shop prices dm shows a new guest with no dm store chosen. Some products listed can be sold out: availability says so. Coupons for dm account holders are not listed. Texts are in German.

### How do I automatically list dm deals on dm.de?

Ask an AI agent connected to Reduck to run reduck/dm.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dm.de/list_deals

### Is there a dm.de API to list dm deals?

You do not need one. "List dm deals" drives the real dm.de pages in a browser, so it works whether or not dm.de offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, maxPrice, minPrice, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements, total_results.

### Do I need to be logged in to dm.de?

No. It only uses pages of dm.de that are reachable without signing in.

### Does it change anything on dm.de, or only read data?

It only reads. It looks things up on dm.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dm.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dm.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dm.de/list_deals
