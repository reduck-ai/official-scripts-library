# List CCC deals

Automatically list CCC deals on ccc.eu. List the products that CCC Poland (ccc.eu) sells below their first price, one page of 25, 50 or 100 at a time: name, brand, colour, price, first price, lowest price of the last 30 days, discount, badges and pictures. tabs lists the sale and promotion pages of the site's menu now, each with the id that tab takes, for example the sale of one brand or category. Without tab, it reads the first sale page of the menu; when the menu has none, it reads the women's shoes with the largest discounts first. Some promotion pages give their discount in the cart: their products then have the discount in badges and no list_price. deals is empty when the page has no product.

- Site: ccc.eu
- Address: `reduck/ccc.eu/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ccc.eu/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ccc.eu/list_deals
```

## Input

- `tab` (string, optional): A sale or promotion page, by its id from tabs.
- `page` (integer, optional): The page of results. has_next_page says when to stop.
- `sort` (string, optional): Largest discount, newest, lowest price or highest price first. Omit for the site's own order.
- `filters` (array, optional): Filters by the id of an option in filters of an earlier call, for example marka:adidas. For several options of one filter, join them with a hyphen: marka:adidas-puma.
- `page_size` (integer, optional): Products per page, as the site offers.
- `price_max` (integer, optional): Highest price, in PLN.
- `price_min` (integer, optional): Lowest price, in PLN.

## Output

- `tab` (string, required): The id of the page read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required)
- `filters` (array, required)
- `page_count` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List CCC deals" do?

List the products that CCC Poland (ccc.eu) sells below their first price, one page of 25, 50 or 100 at a time: name, brand, colour, price, first price, lowest price of the last 30 days, discount, badges and pictures. tabs lists the sale and promotion pages of the site's menu now, each with the id that tab takes, for example the sale of one brand or category. Without tab, it reads the first sale page of the menu; when the menu has none, it reads the women's shoes with the largest discounts first. Some promotion pages give their discount in the cart: their products then have the discount in badges and no list_price. deals is empty when the page has no product.

### How do I automatically list CCC deals on ccc.eu?

Ask an AI agent connected to Reduck to run reduck/ccc.eu/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ccc.eu/list_deals

### Is there a ccc.eu API to list CCC deals?

You do not need one. "List CCC deals" drives the real ccc.eu pages in a browser, so it works whether or not ccc.eu offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters, page_size, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, title, filters, page_count, has_next_page, total_results.

### Do I need to be logged in to ccc.eu?

No. It only uses pages of ccc.eu that are reachable without signing in.

### Does it change anything on ccc.eu, or only read data?

It only reads. It looks things up on ccc.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ccc.eu/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ccc.eu/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ccc.eu/list_deals
