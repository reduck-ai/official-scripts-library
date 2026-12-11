# List Lazada Singapore flash sale deals

Automatically list Lazada Singapore flash sale deals on lazada.sg. List the deals of LazFlash, the flash sale of Lazada Singapore, one page of 20 at a time: each product's item and SKU ids, title, URL, image, flash sale price and price before the discount in SGD, discount in percent, amount saved, deal type, start and end time of the deal, units sold and left, rating, review count, brand and whether it is a LazMall product. Returns the deals places the script reads in tabs. Pass next_cursor back as cursor for the next page; it is null on the last page. The flash sale is personalised, so two calls can list the products in another order.

- Site: lazada.sg
- Address: `reduck/lazada.sg/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.sg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.sg/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs (lazflash). Omit for the flash sale.
- `cursor` (string, optional): next_cursor of the previous call, as it came. Omit for the first page.

## Output

- `tab` (string, required): The id of the deals place read.
- `url` (string, required): The page of the deals place.
- `tabs` (array, required): The deals places this script reads.
- `deals` (array, required)
- `next_cursor` (string | null, required): Pass it as cursor for the next page; null on the last page.
- `page` (integer, optional): The page number of this answer, 1 for the first.

## FAQ

### What does "List Lazada Singapore flash sale deals" do?

List the deals of LazFlash, the flash sale of Lazada Singapore, one page of 20 at a time: each product's item and SKU ids, title, URL, image, flash sale price and price before the discount in SGD, discount in percent, amount saved, deal type, start and end time of the deal, units sold and left, rating, review count, brand and whether it is a LazMall product. Returns the deals places the script reads in tabs. Pass next_cursor back as cursor for the next page; it is null on the last page. The flash sale is personalised, so two calls can list the products in another order.

### How do I automatically list Lazada Singapore flash sale deals on lazada.sg?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/list_deals

### Is there a lazada.sg API to list Lazada Singapore flash sale deals?

You do not need one. "List Lazada Singapore flash sale deals" drives the real lazada.sg pages in a browser, so it works whether or not lazada.sg offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, page, tabs, deals, next_cursor.

### Do I need to be logged in to lazada.sg?

No. It only uses pages of lazada.sg that are reachable without signing in.

### Does it change anything on lazada.sg, or only read data?

It only reads. It looks things up on lazada.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.sg/list_deals
