# List Boyner outlet deals

Automatically list Boyner outlet deals on boyner.com.tr. List the reduced products of boyner.com.tr's (Turkey) outlet, 24 per page: each product's id, link, name, brand, deal price and price before the discount in Turkish lira, the discount label, campaigns, badges, pictures, rating, review count and free delivery. Without a tab it reads the whole outlet; tabs lists the outlet's sections (women's clothing, men's shoes, children…) whose id can be passed back as tab, and sort takes a sort the site offers. Pass next_cursor back as cursor for the next page; it is null on the last page.

- Site: boyner.com.tr
- Address: `reduck/boyner.com.tr/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boyner.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/list_deals
```

## Input

- `tab` (string, optional): A section of the outlet, by its id from tabs. Omit for the whole outlet.
- `sort` (string, optional): onerilen (the default), fiyatArtan, fiyatAzalan, indirimEndusuk (largest discount first), cokSatanlar, favoriSayisi, enYeniler, puan, yorumSayisi.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total_pages` (integer, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List Boyner outlet deals" do?

List the reduced products of boyner.com.tr's (Turkey) outlet, 24 per page: each product's id, link, name, brand, deal price and price before the discount in Turkish lira, the discount label, campaigns, badges, pictures, rating, review count and free delivery. Without a tab it reads the whole outlet; tabs lists the outlet's sections (women's clothing, men's shoes, children…) whose id can be passed back as tab, and sort takes a sort the site offers. Pass next_cursor back as cursor for the next page; it is null on the last page.

### How do I automatically list Boyner outlet deals on boyner.com.tr?

Ask an AI agent connected to Reduck to run reduck/boyner.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/list_deals

### Is there a boyner.com.tr API to list Boyner outlet deals?

You do not need one. "List Boyner outlet deals" drives the real boyner.com.tr pages in a browser, so it works whether or not boyner.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, page, tabs, deals, title, next_cursor, total_pages, total_results.

### Do I need to be logged in to boyner.com.tr?

No. It only uses pages of boyner.com.tr that are reachable without signing in.

### Does it change anything on boyner.com.tr, or only read data?

It only reads. It looks things up on boyner.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boyner.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boyner.com.tr/list_deals
