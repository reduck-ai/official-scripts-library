# List ba&sh deals

Automatically list ba&sh deals on ba-sh.com. List the products that the French ba&sh shop (ba-sh.com) sells below their regular price, one page of up to 60 at a time: each product's name, link, price, price before the discount, discount, pictures and badges. It reads the sale that the shop's menu shows now, whatever its name. tabs gives the pages of that sale (by category and by discount): pass the id of one as tab to read it alone. tab also takes a category of the shop, such as robes: only its reduced products are returned, so a page can hold fewer than total_results suggests. availability is the stock label of a card (sold out, last pieces), and null on a card that shows none. A card shows no delivery line, sizes or rating: Get ba&sh product gives the sizes in stock and the delivery line. deals and tabs are empty when no sale is running.

- Site: ba-sh.com
- Address: `reduck/ba-sh.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ba-sh.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/list_deals
```

## Input

- `tab` (string, optional): A page of the sale, by its id from tabs. Omit for the whole sale.
- `page` (integer, optional): Page of the list, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop. Omit for its default order.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List ba&sh deals" do?

List the products that the French ba&sh shop (ba-sh.com) sells below their regular price, one page of up to 60 at a time: each product's name, link, price, price before the discount, discount, pictures and badges. It reads the sale that the shop's menu shows now, whatever its name. tabs gives the pages of that sale (by category and by discount): pass the id of one as tab to read it alone. tab also takes a category of the shop, such as robes: only its reduced products are returned, so a page can hold fewer than total_results suggests. availability is the stock label of a card (sold out, last pieces), and null on a card that shows none. A card shows no delivery line, sizes or rating: Get ba&sh product gives the sizes in stock and the delivery line. deals and tabs are empty when no sale is running.

### How do I automatically list ba&sh deals on ba-sh.com?

Ask an AI agent connected to Reduck to run reduck/ba-sh.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/list_deals

### Is there a ba-sh.com API to list ba&sh deals?

You do not need one. "List ba&sh deals" drives the real ba-sh.com pages in a browser, so it works whether or not ba-sh.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, title, has_next_page, total_results.

### Do I need to be logged in to ba-sh.com?

No. It only uses pages of ba-sh.com that are reachable without signing in.

### Does it change anything on ba-sh.com, or only read data?

It only reads. It looks things up on ba-sh.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ba-sh.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ba-sh.com/list_deals
