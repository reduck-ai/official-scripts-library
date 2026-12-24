# List Lidl Spain deals

Automatically list Lidl Spain deals on lidl.es. List the products of the Lidl Spain online shop's discounts page (lidl.es, "Todos los descuentos", the Ofertas entry of its home page), 48 a page: each product's id, URL, name, brand, price in euros (mainland Spain), price before discount (earlier or recommended price), discount percent, pictures, stock badge, rating and review count, and badges. Optional: a section of the page by its id from tabs (its categories, for example Hogar y decoración), a sort order (biggest discount first among them) and the page's filters by code:value from filters. Returns the tabs, sorts and filters available, the total count and has_next_page. When the page has no discount, deals is empty.

- Site: lidl.es
- Address: `reduck/lidl.es/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lidl.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lidl.es/list_deals
```

## Input

- `tab` (string, optional): A section of the discounts page, by its id from tabs (a category, for example "Hogar y decoración"). Omit for all discounts.
- `page` (integer, optional): Result page, 48 deals a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevancy (the default), price, price-desc, firstOnlineDate-desc, ratingScore-desc, sh_carts-desc (best sellers), percentageDiscount-desc (biggest discount first).
- `filters` (array, optional): Filters of the discounts page, each as code:value, taken from filters of an earlier call (brand, price, size, colour...).

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sorts` (array, optional)
- `filters` (array, optional)
- `currency` (string, optional)

## FAQ

### What does "List Lidl Spain deals" do?

List the products of the Lidl Spain online shop's discounts page (lidl.es, "Todos los descuentos", the Ofertas entry of its home page), 48 a page: each product's id, URL, name, brand, price in euros (mainland Spain), price before discount (earlier or recommended price), discount percent, pictures, stock badge, rating and review count, and badges. Optional: a section of the page by its id from tabs (its categories, for example Hogar y decoración), a sort order (biggest discount first among them) and the page's filters by code:value from filters. Returns the tabs, sorts and filters available, the total count and has_next_page. When the page has no discount, deals is empty.

### How do I automatically list Lidl Spain deals on lidl.es?

Ask an AI agent connected to Reduck to run reduck/lidl.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.es/list_deals

### Is there a lidl.es API to list Lidl Spain deals?

You do not need one. "List Lidl Spain deals" drives the real lidl.es pages in a browser, so it works whether or not lidl.es offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, sorts, filters, currency, has_next_page, total_results.

### Do I need to be logged in to lidl.es?

No. It only uses pages of lidl.es that are reachable without signing in.

### Does it change anything on lidl.es, or only read data?

It only reads. It looks things up on lidl.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lidl.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lidl.es/list_deals
