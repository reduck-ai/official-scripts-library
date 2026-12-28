# List Decofurn furniture deals

Automatically list Decofurn furniture deals on decofurnsa.co.za. List the reduced products of Decofurn (decofurnsa.co.za), the South African furniture and decor store, one page of up to 30 at a time: id, url (for get-product), name, price in rand, list_price before the reduction, discount label, pictures, rating, review count, options and whether the product is in stock. Without tab, the script reads the sale that the site's On Sale menu shows now, such as Season of Savings, else the store's Sale page. tabs lists these deals pages, each with the id to pass as tab. Takes the site's own sort orders, price range and filters (department, product type, material, colour). When the options of a product have different prices, price is the lowest one and price_is_from is true. The cards show no stock or delivery line, so availability and delivery are null: get-product gives them. A deals page with no product today returns an empty list.

- Site: decofurnsa.co.za
- Address: `reduck/decofurnsa.co.za/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decofurnsa.co.za/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/list_deals
```

## Input

- `tab` (string, optional): An id from tabs, such as sale. Omit for the sale of the site's menu.
- `page` (integer, optional)
- `sort` (string, optional): created-descending is newest first.
- `limit` (integer, optional): The site shows 30 a page. Keep the same limit from one page to the next.
- `filters` (array, optional): Ids of filter values, from the filters of an earlier call for the same tab, such as pf_t_department:BEDROOM. Values of one filter are alternatives.
- `price_max` (number, optional): In rand.
- `price_min` (number, optional): In rand.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List Decofurn furniture deals" do?

List the reduced products of Decofurn (decofurnsa.co.za), the South African furniture and decor store, one page of up to 30 at a time: id, url (for get-product), name, price in rand, list_price before the reduction, discount label, pictures, rating, review count, options and whether the product is in stock. Without tab, the script reads the sale that the site's On Sale menu shows now, such as Season of Savings, else the store's Sale page. tabs lists these deals pages, each with the id to pass as tab. Takes the site's own sort orders, price range and filters (department, product type, material, colour). When the options of a product have different prices, price is the lowest one and price_is_from is true. The cards show no stock or delivery line, so availability and delivery are null: get-product gives them. A deals page with no product today returns an empty list.

### How do I automatically list Decofurn furniture deals on decofurnsa.co.za?

Ask an AI agent connected to Reduck to run reduck/decofurnsa.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/list_deals

### Is there a decofurnsa.co.za API to list Decofurn furniture deals?

You do not need one. "List Decofurn furniture deals" drives the real decofurnsa.co.za pages in a browser, so it works whether or not decofurnsa.co.za offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, filters, currency, has_next_page, total_results.

### Do I need to be logged in to decofurnsa.co.za?

No. It only uses pages of decofurnsa.co.za that are reachable without signing in.

### Does it change anything on decofurnsa.co.za, or only read data?

It only reads. It looks things up on decofurnsa.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decofurnsa.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decofurnsa.co.za/list_deals
