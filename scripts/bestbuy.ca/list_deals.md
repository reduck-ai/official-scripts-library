# List Best Buy Canada deals

Automatically list Best Buy Canada deals on bestbuy.ca. List the products Best Buy Canada (bestbuy.ca) sells below their regular price, one page of 24 at a time, from its Current Offers across the whole catalogue: without a tab, its Top Deals; with a tab, another offer by its id from tabs (On Sale, On Clearance, Open Box, Refurbished, Best Buy Exclusive and the others Best Buy lists, each with its count). Each deal gives its SKU, name, link, image, price, regular price, sale end date, rating, review count, category, seller and whether it is a Marketplace offer, sponsored, on clearance or online only. Optional: a sort by price and the language (English or French). Returns the tab read, the tabs, the total count and whether there is a next page. A page past the last one returns no deals and has_next_page false. When Best Buy refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: bestbuy.ca
- Address: `reduck/bestbuy.ca/list_deals`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestbuy.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/list_deals
```

## Input

- `tab` (string, optional): The id of a tab from tabs of an earlier call, e.g. "currentoffers0enrchstring:On Sale". Omit for Top Deals.
- `lang` (string, optional): Language of the site: en-CA (English) or fr-CA (French).
- `page` (integer, optional): Result page, 24 deals a page.
- `sort` (string, optional): Sort order: relevance (Best Match, the default), price-asc, price-desc.
- `region` (string, optional): Canadian province code that prices are shown for (ON, QC, BC, AB...).

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `tab_name` (string | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "List Best Buy Canada deals" do?

List the products Best Buy Canada (bestbuy.ca) sells below their regular price, one page of 24 at a time, from its Current Offers across the whole catalogue: without a tab, its Top Deals; with a tab, another offer by its id from tabs (On Sale, On Clearance, Open Box, Refurbished, Best Buy Exclusive and the others Best Buy lists, each with its count). Each deal gives its SKU, name, link, image, price, regular price, sale end date, rating, review count, category, seller and whether it is a Marketplace offer, sponsored, on clearance or online only. Optional: a sort by price and the language (English or French). Returns the tab read, the tabs, the total count and whether there is a next page. A page past the last one returns no deals and has_next_page false. When Best Buy refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Best Buy Canada deals on bestbuy.ca?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/list_deals

### Is there a bestbuy.ca API to list Best Buy Canada deals?

You do not need one. "List Best Buy Canada deals" drives the real bestbuy.ca pages in a browser, so it works whether or not bestbuy.ca offers an API for this.

### What information do I need to provide?

Optional: tab, lang, page, sort, region.

### What does it return?

It returns tab, page, tabs, deals, currency, tab_name, total_pages, has_next_page, total_results.

### Do I need to be logged in to bestbuy.ca?

No. It only uses pages of bestbuy.ca that are reachable without signing in.

### Does it change anything on bestbuy.ca, or only read data?

It only reads. It looks things up on bestbuy.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestbuy.ca/list_deals
