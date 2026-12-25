# List Debenhams deals

Automatically list Debenhams deals on debenhams.com. List the products that Debenhams (debenhams.com, the United Kingdom store) sells below their regular price, one page of about 40 at a time. By default it reads the whole sale; tabs lists the pages of the site's Sale menu (women's sale, home sale, outlet, top brands and more), and tab reads one of them by its id. Only the reduced products of a page are asked for, with an optional discount range in percent, a price range in pounds and the site's sort orders. Each deal gives its product id and link (get-product takes both), name, brand, price, the price before the discount, the discount label, the promotion code line, rating, review count, picture and colours. When sizes or colours differ in price, price is the lowest one and price_text says "From". Pass next_cursor back as cursor for the next page; it is null on the last page. A page with no deal, or a cursor past the last page, gives an empty list. A tab that does not exist fails with cause "not_found". The tabs change with the site's events.

- Site: debenhams.com
- Address: `reduck/debenhams.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/debenhams.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/debenhams.com/list_deals
```

## Input

- `tab` (string, optional): A page of the Sale menu, by its id from tabs, for example womens-sale. Default: the whole sale.
- `sort` (string, optional): The site's sort orders.
- `cursor` (integer, optional): next_cursor of the previous page. Default: the first page.
- `maxPrice` (integer, optional): Maximum price, in whole pounds.
- `minPrice` (integer, optional): Minimum price, in whole pounds.
- `maxDiscount` (integer, optional): Maximum discount in percent.
- `minDiscount` (integer, optional): Minimum discount in percent. Default: the tab's own, else 1.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The pages of the Sale menu, in its order.
- `deals` (array, required)
- `title` (string | null, required): The title of the page read. Null when the list is empty.
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List Debenhams deals" do?

List the products that Debenhams (debenhams.com, the United Kingdom store) sells below their regular price, one page of about 40 at a time. By default it reads the whole sale; tabs lists the pages of the site's Sale menu (women's sale, home sale, outlet, top brands and more), and tab reads one of them by its id. Only the reduced products of a page are asked for, with an optional discount range in percent, a price range in pounds and the site's sort orders. Each deal gives its product id and link (get-product takes both), name, brand, price, the price before the discount, the discount label, the promotion code line, rating, review count, picture and colours. When sizes or colours differ in price, price is the lowest one and price_text says "From". Pass next_cursor back as cursor for the next page; it is null on the last page. A page with no deal, or a cursor past the last page, gives an empty list. A tab that does not exist fails with cause "not_found". The tabs change with the site's events.

### How do I automatically list Debenhams deals on debenhams.com?

Ask an AI agent connected to Reduck to run reduck/debenhams.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/debenhams.com/list_deals

### Is there a debenhams.com API to list Debenhams deals?

You do not need one. "List Debenhams deals" drives the real debenhams.com pages in a browser, so it works whether or not debenhams.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, maxPrice, minPrice, maxDiscount, minDiscount.

### What does it return?

It returns tab, url, tabs, deals, title, currency, next_cursor, total_results.

### Do I need to be logged in to debenhams.com?

No. It only uses pages of debenhams.com that are reachable without signing in.

### Does it change anything on debenhams.com, or only read data?

It only reads. It looks things up on debenhams.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/debenhams.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/debenhams.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/debenhams.com/list_deals
