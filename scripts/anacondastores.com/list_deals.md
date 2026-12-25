# List Anaconda deals

Automatically list Anaconda deals on anacondastores.com. List the products on Anaconda's specials pages (anacondastores.com, Australia), 18 at a time: id, name, url, price, list_price (the full price before the sale), club_price (the price for members of the Adventure Club), badges as the card shows them (sale, club, clearance), promotion, rating and picture. Without tab it reads the shop's page of all specials. tabs lists the specials and clearance pages of the shop's menu, by department: pass one of their ids as tab. Sort orders and filters are the shop's own; refinements lists the filters of the page. Pass next_cursor back as cursor for the next page; it is null on the last one. The specials pages also hold clearance products and products with a club price only: those show no full price before a sale, and their list_price is null.

- Site: anacondastores.com
- Address: `reduck/anacondastores.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anacondastores.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/list_deals
```

## Input

- `tab` (string, optional): A specials page, by its id from tabs, for example "c/tents/sale" or "clearance". Default: all specials.
- `sort` (string, optional): Sort order: relevance, price-low-ano (low to high), price-high-ano (high to low), most-popular, top-rated, latest.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `refinements` (array, optional): Filters of the page, each as group:value, taken from the value of an option in refinements of an earlier call, for example "brand:oztrail" or "dealType:OnSale".

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The specials and clearance pages of the shop's menu.
- `deals` (array, required)
- `heading` (string | null, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Anaconda deals" do?

List the products on Anaconda's specials pages (anacondastores.com, Australia), 18 at a time: id, name, url, price, list_price (the full price before the sale), club_price (the price for members of the Adventure Club), badges as the card shows them (sale, club, clearance), promotion, rating and picture. Without tab it reads the shop's page of all specials. tabs lists the specials and clearance pages of the shop's menu, by department: pass one of their ids as tab. Sort orders and filters are the shop's own; refinements lists the filters of the page. Pass next_cursor back as cursor for the next page; it is null on the last one. The specials pages also hold clearance products and products with a club price only: those show no full price before a sale, and their list_price is null.

### How do I automatically list Anaconda deals on anacondastores.com?

Ask an AI agent connected to Reduck to run reduck/anacondastores.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/list_deals

### Is there a anacondastores.com API to list Anaconda deals?

You do not need one. "List Anaconda deals" drives the real anacondastores.com pages in a browser, so it works whether or not anacondastores.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, refinements.

### What does it return?

It returns tab, url, tabs, deals, heading, next_cursor, refinements, total_results.

### Do I need to be logged in to anacondastores.com?

No. It only uses pages of anacondastores.com that are reachable without signing in.

### Does it change anything on anacondastores.com, or only read data?

It only reads. It looks things up on anacondastores.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anacondastores.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anacondastores.com/list_deals
