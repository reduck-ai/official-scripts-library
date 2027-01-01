# List Carhartt deals

Automatically list Carhartt deals on carhartt.com. List the products that Carhartt.com (US store) sells below their original price, from its sale page or one of its sale categories, one page of up to 24 styles at a time. Each deal gives the style number, name, link, price in US dollars, list_price (the original price struck beside it), the price texts as the card draws them (a range when colors or sizes have different prices), picture, badge names and colors. tabs gives the sale categories that the site links to today: pass an id back as tab to read that one only; without it, the whole sale is read. refinements gives the filters of these products (size, gear, sale percentage, color…): pass their values back in refinements. Pass next_cursor back as cursor for the next page; it is null on the last one. deals is empty when nothing is reduced. When Carhartt refuses the browser, the run fails with cause "blocked".

- Site: carhartt.com
- Address: `reduck/carhartt.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carhartt.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carhartt.com/list_deals
```

## Input

- `tab` (string, optional): A sale category, by its id from tabs, e.g. "sale-men". Default: sale, the whole sale.
- `sort` (string, optional): Sort order, as in the page's Sort By list.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call for the same tab, e.g. "classification.Sale:40% Off" or "classification.Gender:Women's". Values of one group are alternatives; different groups all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The sale categories that the menu and the sale page link to.
- `deals` (array, required): The products of the page whose card strikes an original price, in page order.
- `next_cursor` (integer | null, required)
- `refinements` (array, required): The filters the site offers for these products.
- `total_results` (integer, required): The number of products the site counts in this sale category, with these filters.

## FAQ

### What does "List Carhartt deals" do?

List the products that Carhartt.com (US store) sells below their original price, from its sale page or one of its sale categories, one page of up to 24 styles at a time. Each deal gives the style number, name, link, price in US dollars, list_price (the original price struck beside it), the price texts as the card draws them (a range when colors or sizes have different prices), picture, badge names and colors. tabs gives the sale categories that the site links to today: pass an id back as tab to read that one only; without it, the whole sale is read. refinements gives the filters of these products (size, gear, sale percentage, color…): pass their values back in refinements. Pass next_cursor back as cursor for the next page; it is null on the last one. deals is empty when nothing is reduced. When Carhartt refuses the browser, the run fails with cause "blocked".

### How do I automatically list Carhartt deals on carhartt.com?

Ask an AI agent connected to Reduck to run reduck/carhartt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carhartt.com/list_deals

### Is there a carhartt.com API to list Carhartt deals?

You do not need one. "List Carhartt deals" drives the real carhartt.com pages in a browser, so it works whether or not carhartt.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements, total_results.

### Do I need to be logged in to carhartt.com?

No. It only uses pages of carhartt.com that are reachable without signing in.

### Does it change anything on carhartt.com, or only read data?

It only reads. It looks things up on carhartt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carhartt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carhartt.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carhartt.com/list_deals
