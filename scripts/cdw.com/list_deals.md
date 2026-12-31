# List CDW deals

Automatically list CDW deals on cdw.com. List the products of CDW (cdw.com, US) sold below their regular price: the products of one main category of the site (Computers by default; others from tabs, such as Computer Accessories, Monitors, Networking) that show a struck-through price, 72 products of the category per page. Each deal has its CDW product code and link, name, part number, picture, the advertised price and the struck-through price in US dollars, the price label, any instant savings line, the stock and delivery lines, rating and review count. Returns the main categories in tabs, the number of products read on the page, the category's product count and next_page (null on the last page). A page with no reduced product returns an empty list. A category not in tabs is refused.

- Site: cdw.com
- Address: `reduck/cdw.com/list_deals`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdw.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdw.com/list_deals
```

## Input

- `tab` (string, optional): A main category by its id from tabs (for example C for Computers, A for Computer Accessories). Default: Computers.
- `page` (integer, optional): The page of the category, from 1; next_page of the previous call.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required): Pass it back as page; null on the last page.
- `page` (integer, optional)
- `total_products` (integer | null, optional)
- `products_on_page` (integer, optional)

## FAQ

### What does "List CDW deals" do?

List the products of CDW (cdw.com, US) sold below their regular price: the products of one main category of the site (Computers by default; others from tabs, such as Computer Accessories, Monitors, Networking) that show a struck-through price, 72 products of the category per page. Each deal has its CDW product code and link, name, part number, picture, the advertised price and the struck-through price in US dollars, the price label, any instant savings line, the stock and delivery lines, rating and review count. Returns the main categories in tabs, the number of products read on the page, the category's product count and next_page (null on the last page). A page with no reduced product returns an empty list. A category not in tabs is refused.

### How do I automatically list CDW deals on cdw.com?

Ask an AI agent connected to Reduck to run reduck/cdw.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/list_deals

### Is there a cdw.com API to list CDW deals?

You do not need one. "List CDW deals" drives the real cdw.com pages in a browser, so it works whether or not cdw.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, next_page, total_products, products_on_page.

### Do I need to be logged in to cdw.com?

No. It only uses pages of cdw.com that are reachable without signing in.

### Does it change anything on cdw.com, or only read data?

It only reads. It looks things up on cdw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdw.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdw.com/list_deals
