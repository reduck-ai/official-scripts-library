# List eBay deals

Automatically list eBay deals on ebay.com. List the products eBay (ebay.com) sells below their regular price, from its Daily Deals, 24 at a time: the trending deals by default, or one tab of the deals menu (a category such as tech/cell-phones, a top category such as tech, or a featured collection), by the id that tabs gives. Each deal gives its item id (the input of get-product), link, name, price and the struck-through price before the discount, the discount as shown, its picture, the stock note (Almost gone, N sold), the delivery line and its price, and the badge (eBay Refurbished). Returns the deals lists eBay offers today in tabs, how many deals the list holds, and whether a next page exists. A top category is a page of sections with no next page. A tab eBay does not know fails with an error that says so; a list with no deal today returns an empty list.

- Site: ebay.com
- Address: `reduck/ebay.com/list_deals`
- Updated: 2026-12-20 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.com/list_deals
```

## Input

- `tab` (string, optional): A deals list, by its id from tabs (for example trending/all, tech/cell-phones, tech, featured/<name>). Omit for the trending deals.
- `page` (integer, optional): Page, 24 deals each. has_next_page says when to stop.

## Output

- `tab` (string, required): The id of the list read.
- `url` (string, required): The deals page.
- `page` (integer, required)
- `tabs` (array, required): The deals lists of eBay's deals menu and page today; pass an id back as tab.
- `deals` (array, required): The deals, in eBay's order.
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): How many deals the list holds, as eBay counts them. Null on a top category page.

## FAQ

### What does "List eBay deals" do?

List the products eBay (ebay.com) sells below their regular price, from its Daily Deals, 24 at a time: the trending deals by default, or one tab of the deals menu (a category such as tech/cell-phones, a top category such as tech, or a featured collection), by the id that tabs gives. Each deal gives its item id (the input of get-product), link, name, price and the struck-through price before the discount, the discount as shown, its picture, the stock note (Almost gone, N sold), the delivery line and its price, and the badge (eBay Refurbished). Returns the deals lists eBay offers today in tabs, how many deals the list holds, and whether a next page exists. A top category is a page of sections with no next page. A tab eBay does not know fails with an error that says so; a list with no deal today returns an empty list.

### How do I automatically list eBay deals on ebay.com?

Ask an AI agent connected to Reduck to run reduck/ebay.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com/list_deals

### Is there a ebay.com API to list eBay deals?

You do not need one. "List eBay deals" drives the real ebay.com pages in a browser, so it works whether or not ebay.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_next_page.

### Do I need to be logged in to ebay.com?

No. It only uses pages of ebay.com that are reachable without signing in.

### Does it change anything on ebay.com, or only read data?

It only reads. It looks things up on ebay.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.com/list_deals
