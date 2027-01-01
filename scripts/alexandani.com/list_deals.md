# List ALEX AND ANI deals

Automatically list ALEX AND ANI deals on alexandani.com. List the products of a deals page of ALEX AND ANI (alexandani.com), 24 to 48 a page: by default the first page of the shop's deals menu (its current sale), or another one by its id from tabs, which lists the pages of that menu and those of the outlet. Each product has its id, link and handle (both work in get-product), name, price and the struck-through price before the discount, picture, badges, and whether it is sold out (it then has no price). On a page whose offer has a condition, such as Bridal Party 20% Off 3+, the price shown is the one before the offer: coupon gives the offer and list_price is null. Takes the shop's sort orders, filters and price range, and a delivery country among those of its picker (US, CA, GB, IE, AU, NZ). The deals pages change with the shop's sales: take tab ids from tabs. A page or a filter with no product returns an empty list.

- Site: alexandani.com
- Address: `reduck/alexandani.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alexandani.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alexandani.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for the first one of the shop's deals menu.
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `sort` (string, optional): Order of the products. manual is the shop's own (featured), the default.
- `country` (string, optional): Country code of the delivery, from the shop's country picker: US (default), CA, GB, IE, AU or NZ. Prices are then in that country's currency. Another country is refused.
- `filters` (array, optional): The shop's filters as name:value, for example filter.p.product_type:Rings. Take them from filters, with include_filters. Values of one filter are alternatives; different filters all apply.
- `price_max` (number, optional): Highest price, in the currency of the country.
- `price_min` (number, optional): Lowest price, in the currency of the country.
- `include_filters` (boolean, optional): Also return the filters that the page offers.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The shop's deals pages: those of its deals menu, then its outlet.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional): With include_filters: the filters of the page and their values, to pass back in filters. Empty otherwise.
- `tab_name` (string, optional)
- `last_page` (integer, optional)

## FAQ

### What does "List ALEX AND ANI deals" do?

List the products of a deals page of ALEX AND ANI (alexandani.com), 24 to 48 a page: by default the first page of the shop's deals menu (its current sale), or another one by its id from tabs, which lists the pages of that menu and those of the outlet. Each product has its id, link and handle (both work in get-product), name, price and the struck-through price before the discount, picture, badges, and whether it is sold out (it then has no price). On a page whose offer has a condition, such as Bridal Party 20% Off 3+, the price shown is the one before the offer: coupon gives the offer and list_price is null. Takes the shop's sort orders, filters and price range, and a delivery country among those of its picker (US, CA, GB, IE, AU, NZ). The deals pages change with the shop's sales: take tab ids from tabs. A page or a filter with no product returns an empty list.

### How do I automatically list ALEX AND ANI deals on alexandani.com?

Ask an AI agent connected to Reduck to run reduck/alexandani.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alexandani.com/list_deals

### Is there a alexandani.com API to list ALEX AND ANI deals?

You do not need one. "List ALEX AND ANI deals" drives the real alexandani.com pages in a browser, so it works whether or not alexandani.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, country, filters, price_max, price_min, include_filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, tab_name, last_page, has_next_page.

### Do I need to be logged in to alexandani.com?

No. It only uses pages of alexandani.com that are reachable without signing in.

### Does it change anything on alexandani.com, or only read data?

It only reads. It looks things up on alexandani.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alexandani.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alexandani.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alexandani.com/list_deals
