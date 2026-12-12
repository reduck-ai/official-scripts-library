# List MSI US store deals

Automatically list MSI US store deals on msi.com. List the products on sale in the MSI US official store (us-store.msi.com, the shop of msi.com in the United States), one page at a time: each product's id, title, URL, image, sale price and regular price with the text the page shows, the deal label (for example Limited Time Offer), and whether it can be added to the cart now or only offers Notify me. Without a tab it reads the store's Sales page; tabs lists the sale sections of that page (Flash Deals, Combo Deals, Laptop Deals, Certified-System…), whose id can be passed back as tab. Takes the store's sort and page size (12 to 60). Returns the total count and next_page; a section with no product returns deals empty, and an unknown section is refused.

- Site: msi.com
- Address: `reduck/msi.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/msi.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/msi.com/list_deals
```

## Input

- `tab` (string, optional): The id of a sale section from tabs of an earlier call, for example promotions/Flash-Deals. Omit for the whole Sales page.
- `page` (integer, optional): Page number, from 1; next_page of an earlier call.
- `sort` (string, optional): The store's sort: default, name_asc, name_desc, price_asc, price_desc, rating_desc, rating_asc, model_asc, model_desc.
- `page_size` (integer, optional): Products per page, as the store offers: 12, 24, 36, 48 or 60.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `next_page` (integer | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "List MSI US store deals" do?

List the products on sale in the MSI US official store (us-store.msi.com, the shop of msi.com in the United States), one page at a time: each product's id, title, URL, image, sale price and regular price with the text the page shows, the deal label (for example Limited Time Offer), and whether it can be added to the cart now or only offers Notify me. Without a tab it reads the store's Sales page; tabs lists the sale sections of that page (Flash Deals, Combo Deals, Laptop Deals, Certified-System…), whose id can be passed back as tab. Takes the store's sort and page size (12 to 60). Returns the total count and next_page; a section with no product returns deals empty, and an unknown section is refused.

### How do I automatically list MSI US store deals on msi.com?

Ask an AI agent connected to Reduck to run reduck/msi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/list_deals

### Is there a msi.com API to list MSI US store deals?

You do not need one. "List MSI US store deals" drives the real msi.com pages in a browser, so it works whether or not msi.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, next_page, total_pages.

### Do I need to be logged in to msi.com?

No. It only uses pages of msi.com that are reachable without signing in.

### Does it change anything on msi.com, or only read data?

It only reads. It looks things up on msi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/msi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/msi.com/list_deals
