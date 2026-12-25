# List Farmers deals

Automatically list Farmers deals on farmers.co.nz. List the products that the New Zealand department store Farmers (farmers.co.nz) sells below their regular price, one page at a time: product number, name, URL, price and price before the discount in New Zealand dollars, picture and badge. Without tab, reads the store's Promotions page for its current deals pages and clearance pages, returns them in tabs, and lists the reduced products of the first one. Pass the id of a tab to read that place only; tabs then holds the clearance pages. Pass next_cursor back as cursor for the next page; it is null on the last page. Deals pages change with each sale; the clearance pages stay. deals is empty when a place has no reduced product.

- Site: farmers.co.nz
- Address: `reduck/farmers.co.nz/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farmers.co.nz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example /women/womens-clearance. Omit for the first deals page of the store.
- `sort` (string, optional): Sort order: relevance-desc, arrivaldate-desc (newest arrivals), name-asc, name-desc, productsalepricegross-asc (lowest price first), productsalepricegross-desc. Omit for the store's default order.
- `cursor` (integer, optional): next_cursor of the previous page, with the same tab and sort; 0 for the first page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Farmers deals" do?

List the products that the New Zealand department store Farmers (farmers.co.nz) sells below their regular price, one page at a time: product number, name, URL, price and price before the discount in New Zealand dollars, picture and badge. Without tab, reads the store's Promotions page for its current deals pages and clearance pages, returns them in tabs, and lists the reduced products of the first one. Pass the id of a tab to read that place only; tabs then holds the clearance pages. Pass next_cursor back as cursor for the next page; it is null on the last page. Deals pages change with each sale; the clearance pages stay. deals is empty when a place has no reduced product.

### How do I automatically list Farmers deals on farmers.co.nz?

Ask an AI agent connected to Reduck to run reduck/farmers.co.nz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/list_deals

### Is there a farmers.co.nz API to list Farmers deals?

You do not need one. "List Farmers deals" drives the real farmers.co.nz pages in a browser, so it works whether or not farmers.co.nz offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to farmers.co.nz?

No. It only uses pages of farmers.co.nz that are reachable without signing in.

### Does it change anything on farmers.co.nz, or only read data?

It only reads. It looks things up on farmers.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farmers.co.nz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farmers.co.nz/list_deals
