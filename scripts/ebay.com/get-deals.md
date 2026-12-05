# Get eBay deals

Automatically get eBay deals on ebay.com. List eBay's Daily Deals, 24 at a time, with their price, discount and stock note.

- Site: ebay.com
- Address: `reduck/ebay.com/get-deals`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

Use it to follow eBay's trending deals, the deals of one category, or one featured collection. Each deal has its title, price, struck-through price, discount, delivery line, picture and link, and its id for Get eBay product. A category that eBay does not know gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.com/get-deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.com/get-deals
```

## Input

- `page` (integer, optional): Page, 24 deals each. hasNextPage says when to stop.
- `category` (string, optional): The deals list, as its path after ebay.com/deals/: trending/all (trending deals, the default), a category such as tech/cell-phones or home-garden/kitchen-dining-bar, a top category such as tech, or a featured collection such as featured/<name>.

## Output

- `page` (integer, required)
- `items` (array, required): The deals, in eBay's order.
- `category` (string, required)
- `hasNextPage` (boolean, required)
- `url` (string, optional): The deals page.
- `total` (integer | null, optional): How many deals the list holds, as eBay counts them (Showing 48 of 136). Null on a top category page.

## FAQ

### What does "Get eBay deals" do?

List eBay's Daily Deals (ebay.com/deals), 24 at a time: the trending deals, the deals of one category (for example tech/cell-phones or fashion/watches, the paths of the deals menu), or one featured collection (featured/<name>, as linked from the deals page). A top category alone (for example tech) is a page of sections: its deals are read as drawn, with no next page. Each deal gives its item id (the input of Get eBay product), link, title, price, struck-through price and discount as shown, the delivery line, the stock note (Almost gone, N sold), the badge (eBay Refurbished) and picture, plus how many deals the list holds. A category that eBay does not know returns an empty list.

### How do I automatically get eBay deals on ebay.com?

Ask an AI agent connected to Reduck to run reduck/ebay.com/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com/get-deals

### Is there a ebay.com API to get eBay deals?

You do not need one. "Get eBay deals" drives the real ebay.com pages in a browser, so it works whether or not ebay.com offers an API for this.

### What information do I need to provide?

Optional: page, category.

### What does it return?

It returns url, page, items, total, category, hasNextPage.

### Do I need to be logged in to ebay.com?

No. It only uses pages of ebay.com that are reachable without signing in.

### Does it change anything on ebay.com, or only read data?

It only reads. It looks things up on ebay.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.com/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com/get-deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.com/get-deals
