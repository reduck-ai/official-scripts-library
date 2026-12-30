# List Blibli flash sale deals

Automatically list Blibli flash sale deals on blibli.com. List the deals of Blibli's Flash Sale page (Indonesia), 24 at a time: each deal's SKU (the id Get a Blibli product takes), name, url, images, price as the card shows it (after the voucher Blibli applies by itself, when it shows one), flash sale price, list price, discount, stock left as Blibli labels it, seller, location, campaign and the end of the sale. tabs lists the flash sale's schedules (today's and the coming days'), each with its id, start and end; pass an id as tab to read that schedule, or omit it for the one running now. sort takes the page's sort orders. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices are in Indonesian rupiah.

- Site: blibli.com
- Address: `reduck/blibli.com/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blibli.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blibli.com/list_deals
```

## Input

- `tab` (string, optional): A schedule of the flash sale, by its id from tabs. Omit for the one running now.
- `sort` (string, optional): Sort order as the page offers it: Relevansi, Hampir habis, Diskon terbesar, Sisa stok terbanyak, Harga termurah, Harga termahal, Paling dicari.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Blibli flash sale deals" do?

List the deals of Blibli's Flash Sale page (Indonesia), 24 at a time: each deal's SKU (the id Get a Blibli product takes), name, url, images, price as the card shows it (after the voucher Blibli applies by itself, when it shows one), flash sale price, list price, discount, stock left as Blibli labels it, seller, location, campaign and the end of the sale. tabs lists the flash sale's schedules (today's and the coming days'), each with its id, start and end; pass an id as tab to read that schedule, or omit it for the one running now. sort takes the page's sort orders. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices are in Indonesian rupiah.

### How do I automatically list Blibli flash sale deals on blibli.com?

Ask an AI agent connected to Reduck to run reduck/blibli.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blibli.com/list_deals

### Is there a blibli.com API to list Blibli flash sale deals?

You do not need one. "List Blibli flash sale deals" drives the real blibli.com pages in a browser, so it works whether or not blibli.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, next_cursor.

### Do I need to be logged in to blibli.com?

No. It only uses pages of blibli.com that are reachable without signing in.

### Does it change anything on blibli.com, or only read data?

It only reads. It looks things up on blibli.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blibli.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blibli.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blibli.com/list_deals
