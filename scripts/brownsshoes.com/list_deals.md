# List Browns Shoes deals

Automatically list Browns Shoes deals on brownsshoes.com. List the products Browns Shoes (brownsshoes.com, Canada) sells below their regular price, one page of up to 48 at a time: each product's name, brand, gender, color, price, regular price, discount as the page writes it (for example 38% off), badges (for example Extra 25% off applied, already in the price), picture and link. Without tab, it reads the whole sale. tabs lists the deals pages of the store's menu (women's, men's and kids' sale, by type of shoe, by brand): pass one of their ids as tab. Optional: the store's sort and filters (price range, brand, size, color, gender, material); set includeRefinements to list every filter with its values. Pass next_cursor back as cursor for the next page: it is null on the last one. A deals page with no reduced product today returns an empty list. The list shows no stock, delivery or rating: Get Browns Shoes product gives them. Pages are in English, or in French with language: tab ids then differ.

- Site: brownsshoes.com
- Address: `reduck/brownsshoes.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brownsshoes.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, such as womens-boots-sale. Omit for the whole sale.
- `sort` (string, optional): One of the values of sorts, such as price-ascending or price-descending. Omit for the store's own order.
- `limit` (integer, optional): The most products to return from the page.
- `cursor` (integer, optional): next_cursor of the previous call; 1 for the first page. A page holds 48 products.
- `language` (string, optional): The language of the store's pages.
- `maxPrice` (number, optional): Highest price, in Canadian dollars.
- `minPrice` (number, optional): Lowest price, in Canadian dollars.
- `refinements` (array, optional): Filters as id:value, from refinements of a call with includeRefinements, such as filter.p.vendor:UGG or filter.v.option.size:8. Several values of one group are combined as the store does.
- `includeRefinements` (boolean, optional): Also return every filter of the list with its values (brand, size, color, gender, material): a long list.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `sorts` (array, optional)
- `title` (string | null, optional)
- `refinements` (array | null, optional): The filters of this list, when includeRefinements is set. Pass one as id:value.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Browns Shoes deals" do?

List the products Browns Shoes (brownsshoes.com, Canada) sells below their regular price, one page of up to 48 at a time: each product's name, brand, gender, color, price, regular price, discount as the page writes it (for example 38% off), badges (for example Extra 25% off applied, already in the price), picture and link. Without tab, it reads the whole sale. tabs lists the deals pages of the store's menu (women's, men's and kids' sale, by type of shoe, by brand): pass one of their ids as tab. Optional: the store's sort and filters (price range, brand, size, color, gender, material); set includeRefinements to list every filter with its values. Pass next_cursor back as cursor for the next page: it is null on the last one. A deals page with no reduced product today returns an empty list. The list shows no stock, delivery or rating: Get Browns Shoes product gives them. Pages are in English, or in French with language: tab ids then differ.

### How do I automatically list Browns Shoes deals on brownsshoes.com?

Ask an AI agent connected to Reduck to run reduck/brownsshoes.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/list_deals

### Is there a brownsshoes.com API to list Browns Shoes deals?

You do not need one. "List Browns Shoes deals" drives the real brownsshoes.com pages in a browser, so it works whether or not brownsshoes.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, language, maxPrice, minPrice, refinements, includeRefinements.

### What does it return?

It returns tab, url, tabs, deals, sorts, title, next_cursor, refinements, total_results.

### Do I need to be logged in to brownsshoes.com?

No. It only uses pages of brownsshoes.com that are reachable without signing in.

### Does it change anything on brownsshoes.com, or only read data?

It only reads. It looks things up on brownsshoes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brownsshoes.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brownsshoes.com/list_deals
