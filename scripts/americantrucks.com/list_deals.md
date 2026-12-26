# List AmericanTrucks deals

Automatically list AmericanTrucks deals on americantrucks.com. List the products americantrucks.com sells below their regular price, 30 a page: each with its price, the price before the discount, the Sale label, pictures, rating, delivery line and URL. Without tab, it reads the Just Reduced page, which holds everything on sale. tabs gives the deals pages of the site's Deals menu (Clearance, Just Reduced, Open Box): pass an id back as tab to read that one. On the Open Box page, open_box_price is the reduced price, and price is the price of a new one. list_price is null for a product whose discount is on some variants only, or comes from a coupon, which coupon then gives. With include_filters, filters gives the values to narrow a page with (category, brand, price and more), each used as group:value in refinements. A page past the last one returns no deals.

- Site: americantrucks.com
- Address: `reduck/americantrucks.com/list_deals`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americantrucks.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example at-clearance-parts. Default: just-reduced.
- `page` (integer, optional): Result page, 30 products each.
- `sort` (string, optional): Sort order, as the site names it.
- `zipCode` (string, optional): A US postal code to deliver to, for example 10001. The site also takes a Canadian one. Without it, the site picks one from the browser's address.
- `refinements` (array, optional): Filters as group:value, from filters of an earlier call, for example Subcategory:Cold Air Intakes or Brand:Airaid. One value for each group.
- `include_filters` (boolean, optional): Also return the filters the site offers on this page. The list is long.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional)
- `total_results` (integer | null, optional): The number of products the page counts. The site stops counting at 10,000.

## FAQ

### What does "List AmericanTrucks deals" do?

List the products americantrucks.com sells below their regular price, 30 a page: each with its price, the price before the discount, the Sale label, pictures, rating, delivery line and URL. Without tab, it reads the Just Reduced page, which holds everything on sale. tabs gives the deals pages of the site's Deals menu (Clearance, Just Reduced, Open Box): pass an id back as tab to read that one. On the Open Box page, open_box_price is the reduced price, and price is the price of a new one. list_price is null for a product whose discount is on some variants only, or comes from a coupon, which coupon then gives. With include_filters, filters gives the values to narrow a page with (category, brand, price and more), each used as group:value in refinements. A page past the last one returns no deals.

### How do I automatically list AmericanTrucks deals on americantrucks.com?

Ask an AI agent connected to Reduck to run reduck/americantrucks.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/list_deals

### Is there a americantrucks.com API to list AmericanTrucks deals?

You do not need one. "List AmericanTrucks deals" drives the real americantrucks.com pages in a browser, so it works whether or not americantrucks.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, zipCode, refinements, include_filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, has_next_page, total_results.

### Do I need to be logged in to americantrucks.com?

No. It only uses pages of americantrucks.com that are reachable without signing in.

### Does it change anything on americantrucks.com, or only read data?

It only reads. It looks things up on americantrucks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americantrucks.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americantrucks.com/list_deals
