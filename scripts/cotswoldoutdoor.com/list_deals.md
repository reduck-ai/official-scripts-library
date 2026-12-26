# List Cotswold Outdoor deals

Automatically list Cotswold Outdoor deals on cotswoldoutdoor.com. List the products of the deals pages of Cotswold Outdoor (cotswoldoutdoor.com, UK), up to 48 at a time: each with its name, brand, colour, reduced price and price before the discount in pounds, discount and other labels, rating, sizes in stock and pictures. By default it reads the shop's Sale page, or its clearance page when there is no sale. tabs lists the shop's other deals pages (by department, brand or activity, and clearance): pass an id back as tab to read that one. The shop's sort orders, price range and filters apply. Pass next_cursor back as cursor for the next page; it is null on the last one. The shop can put a product with no discount on these pages: its list_price is then null. A page with no product gives an empty list.

- Site: cotswoldoutdoor.com
- Address: `reduck/cotswoldoutdoor.com/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cotswoldoutdoor.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example sale/mens or clearance). Omit for the shop's Sale page.
- `sort` (string, optional): Sort order: bestselling (the shop's default), price, date_first_online,desc (newest first), average_rating,desc (best rated first) or uk_v_saving_percentage,desc (highest discount first).
- `limit` (integer, optional): The most deals to return from the page.
- `cursor` (integer, optional): next_cursor of the previous call; 1 for the first page.
- `filters` (array, optional): The shop's filters as group:value, for example uk_fh_gender:womens;unisex. Take them from filters of an earlier call with include_filters.
- `price_max` (number, optional): Maximum price, in pounds.
- `price_min` (number, optional): Minimum price, in pounds.
- `include_filters` (boolean, optional): Also return the filters the page offers, with their values.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages found on the shop.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `title` (string | null, optional): The name of the deals page, as the shop writes it.
- `filters` (array | null, optional): The filters the page offers, when include_filters is set. Null otherwise.
- `total_results` (integer, optional): The number of products the shop counts on this page.

## FAQ

### What does "List Cotswold Outdoor deals" do?

List the products of the deals pages of Cotswold Outdoor (cotswoldoutdoor.com, UK), up to 48 at a time: each with its name, brand, colour, reduced price and price before the discount in pounds, discount and other labels, rating, sizes in stock and pictures. By default it reads the shop's Sale page, or its clearance page when there is no sale. tabs lists the shop's other deals pages (by department, brand or activity, and clearance): pass an id back as tab to read that one. The shop's sort orders, price range and filters apply. Pass next_cursor back as cursor for the next page; it is null on the last one. The shop can put a product with no discount on these pages: its list_price is then null. A page with no product gives an empty list.

### How do I automatically list Cotswold Outdoor deals on cotswoldoutdoor.com?

Ask an AI agent connected to Reduck to run reduck/cotswoldoutdoor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/list_deals

### Is there a cotswoldoutdoor.com API to list Cotswold Outdoor deals?

You do not need one. "List Cotswold Outdoor deals" drives the real cotswoldoutdoor.com pages in a browser, so it works whether or not cotswoldoutdoor.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, filters, price_max, price_min, include_filters.

### What does it return?

It returns tab, url, tabs, deals, title, filters, next_cursor, total_results.

### Do I need to be logged in to cotswoldoutdoor.com?

No. It only uses pages of cotswoldoutdoor.com that are reachable without signing in.

### Does it change anything on cotswoldoutdoor.com, or only read data?

It only reads. It looks things up on cotswoldoutdoor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cotswoldoutdoor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cotswoldoutdoor.com/list_deals
