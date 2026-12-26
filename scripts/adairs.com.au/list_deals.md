# List Adairs deals

Automatically list Adairs deals on adairs.com.au. List the reduced products of Adairs (adairs.com.au, Australia), 29 a page, from the sale and clearance pages of its menu. Without tab it reads the whole Sale page; tabs lists the sale and clearance pages of the menu (all clearance, bedlinen, furniture, homewares, bathroom, kids…), whose id goes back as tab. Each deal has its product code, link (which Get Adairs product takes), name, brand, price in Australian dollars and the struck-through price before the discount, the Linen Lovers member price, the offer line (for example "Save up to 40%"), badge, pictures, rating and review count. A product sold in several sizes shows a range: price is its lowest and price_max its highest. Optional sort, page and filters taken from the filters of an earlier answer. A sale page with no product returns an empty list; a tab the shop does not have is refused with the list of those it has.

- Site: adairs.com.au
- Address: `reduck/adairs.com.au/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adairs.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/list_deals
```

## Input

- `tab` (string, optional): A sale or clearance page, by its id from tabs, for example sales/clearance. The whole Sale page when omitted.
- `page` (integer, optional): Page of the list, 29 products each.
- `sort` (string, optional): The shop's sort order. Recommended when omitted.
- `filters` (array, optional): Filters as group:value, taken from filters of an earlier answer, for example "brand_uFilter:Adairs Kids". Values of one group add up.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Adairs deals" do?

List the reduced products of Adairs (adairs.com.au, Australia), 29 a page, from the sale and clearance pages of its menu. Without tab it reads the whole Sale page; tabs lists the sale and clearance pages of the menu (all clearance, bedlinen, furniture, homewares, bathroom, kids…), whose id goes back as tab. Each deal has its product code, link (which Get Adairs product takes), name, brand, price in Australian dollars and the struck-through price before the discount, the Linen Lovers member price, the offer line (for example "Save up to 40%"), badge, pictures, rating and review count. A product sold in several sizes shows a range: price is its lowest and price_max its highest. Optional sort, page and filters taken from the filters of an earlier answer. A sale page with no product returns an empty list; a tab the shop does not have is refused with the list of those it has.

### How do I automatically list Adairs deals on adairs.com.au?

Ask an AI agent connected to Reduck to run reduck/adairs.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/list_deals

### Is there a adairs.com.au API to list Adairs deals?

You do not need one. "List Adairs deals" drives the real adairs.com.au pages in a browser, so it works whether or not adairs.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, currency, total_count, has_next_page.

### Do I need to be logged in to adairs.com.au?

No. It only uses pages of adairs.com.au that are reachable without signing in.

### Does it change anything on adairs.com.au, or only read data?

It only reads. It looks things up on adairs.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adairs.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adairs.com.au/list_deals
