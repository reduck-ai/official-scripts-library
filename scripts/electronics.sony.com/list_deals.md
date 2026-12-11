# List Sony Electronics US deals

Automatically list Sony Electronics US deals on electronics.sony.com. List the products Sony Electronics' US store (electronics.sony.com) sells on offer now, 12 per page as the store's listing shows them: each product's name, URL, model code, sale price and original price in USD with their text, the saving ("$111.99") and percent off the store gives, its badges (for example "New"), the colour or size shown, stock status, delivery message and pictures. The default view is the store's "On Sale" offers; tabs lists the other offer types of the store (Bundle Savings, Free with Purchase) with their ids, and categories lists the categories that have offers, with their ids, to narrow the list. Sort by relevance, price or name. Pass next_page back as page for the next 12; it is null on the last page. Products of the bundle or gift tabs can have no original price: original_price is then null. An unknown tab id is refused and the valid ids are named; a category id with no offer (or one the store does not have) gives an empty list.

- Site: electronics.sony.com
- Address: `reduck/electronics.sony.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronics.sony.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/list_deals
```

## Input

- `tab` (string, optional): The offer type to list, by its id from tabs of an earlier call: on_sale (default), bundle_savings or free_with_purchase.
- `page` (integer, optional): 0 for the first 12 products; next_page of the previous call for the next 12.
- `sort` (string, optional): Order of the list, as the store offers it: relevance, price-asc (lowest first), price-desc (highest first), name-asc, name-desc.
- `category` (string, optional): Optional category id from categories of an earlier call (for example 10132 for Televisions, 10187 for Headphones). Omit for every category.

## Output

- `tab` (string, required): The id of the offer type listed.
- `url` (string, required): The store page that shows this list.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required): Pass as page for the next 12 products; null on the last page.
- `categories` (array, required)
- `total_results` (integer, required): How many products the store lists for this view.
- `sort` (string, optional)
- `category` (string | null, optional): The category id the list is narrowed to, or null.

## FAQ

### What does "List Sony Electronics US deals" do?

List the products Sony Electronics' US store (electronics.sony.com) sells on offer now, 12 per page as the store's listing shows them: each product's name, URL, model code, sale price and original price in USD with their text, the saving ("$111.99") and percent off the store gives, its badges (for example "New"), the colour or size shown, stock status, delivery message and pictures. The default view is the store's "On Sale" offers; tabs lists the other offer types of the store (Bundle Savings, Free with Purchase) with their ids, and categories lists the categories that have offers, with their ids, to narrow the list. Sort by relevance, price or name. Pass next_page back as page for the next 12; it is null on the last page. Products of the bundle or gift tabs can have no original price: original_price is then null. An unknown tab id is refused and the valid ids are named; a category id with no offer (or one the store does not have) gives an empty list.

### How do I automatically list Sony Electronics US deals on electronics.sony.com?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/list_deals

### Is there a electronics.sony.com API to list Sony Electronics US deals?

You do not need one. "List Sony Electronics US deals" drives the real electronics.sony.com pages in a browser, so it works whether or not electronics.sony.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, category.

### What does it return?

It returns tab, url, page, sort, tabs, deals, category, next_page, categories, total_results.

### Do I need to be logged in to electronics.sony.com?

No. It only uses pages of electronics.sony.com that are reachable without signing in.

### Does it change anything on electronics.sony.com, or only read data?

It only reads. It looks things up on electronics.sony.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronics.sony.com/list_deals
