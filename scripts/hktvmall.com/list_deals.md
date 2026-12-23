# List HKTVmall deals

Automatically list HKTVmall deals on hktvmall.com. List the offers of HKTVmall's Deals page (Hong Kong; mostly e-vouchers for dining, beauty and health services, leisure and travel), 24 a page: each deal's title as the card writes it, the product it opens (code, name, URL), its pictures, deal price and price before the discount in HKD, whether the price is a starting price (the card's "UP"), store, rating, review count and stock. Returns the page's tabs (All Deals, Dining, Beauty & Health Service, Leisure / Other Service, Travel) with their ids: pass one as tab to read that tab only. Pass next_page back as page for the next page; it is null on the last page.

- Site: hktvmall.com
- Address: `reduck/hktvmall.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hktvmall.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the Deals page, by its id from tabs (for example 001_sale_landing_category_Dining). Omit for All Deals.
- `page` (integer, optional): Page of 24 deals; next_page gives the next one.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `next_page` (integer | null, required)

## FAQ

### What does "List HKTVmall deals" do?

List the offers of HKTVmall's Deals page (Hong Kong; mostly e-vouchers for dining, beauty and health services, leisure and travel), 24 a page: each deal's title as the card writes it, the product it opens (code, name, URL), its pictures, deal price and price before the discount in HKD, whether the price is a starting price (the card's "UP"), store, rating, review count and stock. Returns the page's tabs (All Deals, Dining, Beauty & Health Service, Leisure / Other Service, Travel) with their ids: pass one as tab to read that tab only. Pass next_page back as page for the next page; it is null on the last page.

### How do I automatically list HKTVmall deals on hktvmall.com?

Ask an AI agent connected to Reduck to run reduck/hktvmall.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/list_deals

### Is there a hktvmall.com API to list HKTVmall deals?

You do not need one. "List HKTVmall deals" drives the real hktvmall.com pages in a browser, so it works whether or not hktvmall.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, next_page.

### Do I need to be logged in to hktvmall.com?

No. It only uses pages of hktvmall.com that are reachable without signing in.

### Does it change anything on hktvmall.com, or only read data?

It only reads. It looks things up on hktvmall.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hktvmall.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hktvmall.com/list_deals
