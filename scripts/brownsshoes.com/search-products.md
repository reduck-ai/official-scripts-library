# Search Browns Shoes products

Automatically search Browns Shoes products on brownsshoes.com. Search Browns Shoes (brownsshoes.com, Canada) by words, with the store's own sort and filters: price range, brand, size, color, gender, material. Returns one page of products, each with its name, brand, gender, color, price, regular price before a reduction, discount, badges, picture and link, plus the number of results and whether there is a next page. A page holds 24 products, or 48 when the words are a brand (ugg, blundstone): the store then answers with that brand's page, and url says so. The price already includes the reductions the badges name, such as Extra 25% off applied. A search with no match returns an empty list: the products the store recommends in its place are left out. The store counts and shows 1000 results at most. Words that open a help page or the gift cards fail with an error that gives that page. Set includeRefinements to list every filter with its values. The list shows no stock, delivery or rating: Get Browns Shoes product gives them. zipCode takes a Canadian postal code: the store delivers in Canada only, and its results and prices do not change with the place. Pages are in English, or in French with language.

- Site: brownsshoes.com
- Address: `reduck/brownsshoes.com/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brownsshoes.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/search-products
```

## Input

- `query` (string, required): The words to search for.
- `page` (integer, optional): The page of results: 24 products each, or 48 when the store answers with the page of a brand.
- `sort` (string, optional): One of the values of sorts, such as price-ascending or price-descending. Omit for the store's own order.
- `limit` (integer, optional): The most products to return from the page.
- `zipCode` (string, optional): A Canadian postal code, such as V6B 1A1, set in the store's location box. The results and prices are the same everywhere in Canada: ships_to then names the place, and get-product gives its delivery time.
- `language` (string, optional): The language of the store's pages.
- `maxPrice` (number, optional): Highest price, in Canadian dollars.
- `minPrice` (number, optional): Lowest price, in Canadian dollars.
- `refinements` (array, optional): Filters as id:value, from refinements of a call with includeRefinements, such as filter.p.vendor:UGG or filter.v.option.size:8. Several values of one group are combined as the store does.
- `includeRefinements` (boolean, optional): Also return every filter of the list with its values (brand, size, color, gender, material): a long list.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): As the store counts them: it stops at 1000.
- `page` (integer, optional)
- `sorts` (array, optional)
- `title` (string | null, optional)
- `refinements` (array | null, optional): The filters of this list, when includeRefinements is set. Pass one as id:value.

## FAQ

### What does "Search Browns Shoes products" do?

Search Browns Shoes (brownsshoes.com, Canada) by words, with the store's own sort and filters: price range, brand, size, color, gender, material. Returns one page of products, each with its name, brand, gender, color, price, regular price before a reduction, discount, badges, picture and link, plus the number of results and whether there is a next page. A page holds 24 products, or 48 when the words are a brand (ugg, blundstone): the store then answers with that brand's page, and url says so. The price already includes the reductions the badges name, such as Extra 25% off applied. A search with no match returns an empty list: the products the store recommends in its place are left out. The store counts and shows 1000 results at most. Words that open a help page or the gift cards fail with an error that gives that page. Set includeRefinements to list every filter with its values. The list shows no stock, delivery or rating: Get Browns Shoes product gives them. zipCode takes a Canadian postal code: the store delivers in Canada only, and its results and prices do not change with the place. Pages are in English, or in French with language.

### How do I automatically search Browns Shoes products on brownsshoes.com?

Ask an AI agent connected to Reduck to run reduck/brownsshoes.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/search-products

### Is there a brownsshoes.com API to search Browns Shoes products?

You do not need one. "Search Browns Shoes products" drives the real brownsshoes.com pages in a browser, so it works whether or not brownsshoes.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, language, maxPrice, minPrice, refinements, includeRefinements.

### What does it return?

It returns url, page, items, query, sorts, title, refinements, has_next_page, total_results.

### Do I need to be logged in to brownsshoes.com?

No. It only uses pages of brownsshoes.com that are reachable without signing in.

### Does it change anything on brownsshoes.com, or only read data?

It only reads. It looks things up on brownsshoes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brownsshoes.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brownsshoes.com/search-products
