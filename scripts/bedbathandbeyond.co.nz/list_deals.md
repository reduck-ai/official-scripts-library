# List Bed Bath & Beyond NZ deals

Automatically list Bed Bath & Beyond NZ deals on bedbathandbeyond.co.nz. List the products in the deals places of the New Zealand store Bed Bath & Beyond (bedbathandbeyond.co.nz), one page of the store at a time (up to 36): product id, name, URL, price and price before the discount in New Zealand dollars, picture, colours and badges such as 60% OFF or CLEARANCE. Without tab, reads the deals page of the store's menu. tabs gives the store's deals places: that page, the offers of its home page, which change with each sale, and its clearance. Pass an id back as tab to read that place only. Pass next_cursor back as cursor for the next page; it is null on the last one. A clearance product shows no earlier price: list_price is then null. reduced is false for a product the store shows at its regular price, which can be in a place between sales. deals is empty when a place has no product.

- Site: bedbathandbeyond.co.nz
- Address: `reduck/bedbathandbeyond.co.nz/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bedbathandbeyond.co.nz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs, for example clearance. Omit for the store's main deals page.
- `sort` (string, optional): Sort order of the store: manual is Featured, created-descending is newest first. Omit for the store's default order.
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

### What does "List Bed Bath & Beyond NZ deals" do?

List the products in the deals places of the New Zealand store Bed Bath & Beyond (bedbathandbeyond.co.nz), one page of the store at a time (up to 36): product id, name, URL, price and price before the discount in New Zealand dollars, picture, colours and badges such as 60% OFF or CLEARANCE. Without tab, reads the deals page of the store's menu. tabs gives the store's deals places: that page, the offers of its home page, which change with each sale, and its clearance. Pass an id back as tab to read that place only. Pass next_cursor back as cursor for the next page; it is null on the last one. A clearance product shows no earlier price: list_price is then null. reduced is false for a product the store shows at its regular price, which can be in a place between sales. deals is empty when a place has no product.

### How do I automatically list Bed Bath & Beyond NZ deals on bedbathandbeyond.co.nz?

Ask an AI agent connected to Reduck to run reduck/bedbathandbeyond.co.nz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/list_deals

### Is there a bedbathandbeyond.co.nz API to list Bed Bath & Beyond NZ deals?

You do not need one. "List Bed Bath & Beyond NZ deals" drives the real bedbathandbeyond.co.nz pages in a browser, so it works whether or not bedbathandbeyond.co.nz offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to bedbathandbeyond.co.nz?

No. It only uses pages of bedbathandbeyond.co.nz that are reachable without signing in.

### Does it change anything on bedbathandbeyond.co.nz, or only read data?

It only reads. It looks things up on bedbathandbeyond.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bedbathandbeyond.co.nz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bedbathandbeyond.co.nz/list_deals
