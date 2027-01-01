# List Acer US store deals

Automatically list Acer US store deals on acer.com. List the products on sale in the Acer US store (store.acer.com/en-us/sale, the Deals page of acer.com): each product's id, part number, title, URL, image, sale price and regular price with the text the page shows, the discount label (for example Save 50%) and stock status. Without a tab it reads the whole sale; tabs lists the product categories of the sale (Gaming Monitors, Everyday Laptops…), whose id can be passed back as tab. Pages of page_size products (10 by default); next_page gives the next one. A category with nothing on sale returns deals empty.

- Site: acer.com
- Address: `reduck/acer.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/list_deals
```

## Input

- `tab` (string, optional): A category of the sale, by its id from tabs (for example 545, Gaming Monitors). Omit for the whole sale.
- `page` (integer, optional): Page of results; next_page of the previous call.
- `page_size` (integer, optional): Products per page, as the store's Show menu offers.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, optional)
- `next_page` (integer | null, optional)
- `total_count` (integer | null, optional)

## FAQ

### What does "List Acer US store deals" do?

List the products on sale in the Acer US store (store.acer.com/en-us/sale, the Deals page of acer.com): each product's id, part number, title, URL, image, sale price and regular price with the text the page shows, the discount label (for example Save 50%) and stock status. Without a tab it reads the whole sale; tabs lists the product categories of the sale (Gaming Monitors, Everyday Laptops…), whose id can be passed back as tab. Pages of page_size products (10 by default); next_page gives the next one. A category with nothing on sale returns deals empty.

### How do I automatically list Acer US store deals on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/list_deals

### Is there a acer.com API to list Acer US store deals?

You do not need one. "List Acer US store deals" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, title, next_page, total_count.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It only reads. It looks things up on acer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/list_deals
