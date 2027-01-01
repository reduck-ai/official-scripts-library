# Search bonprix.fr products

Automatically search bonprix.fr products on bonprix.fr. Search bonprix France (bonprix.fr: fashion, lingerie, shoes, home) by free text or article number, with the shop's own sort orders, price range and filters. Returns one page of results in the shop's order: each product's link and id (Get bonprix.fr product takes both), name, the colour shown, price in euros, the struck-through price, the best price of the last 30 days and the previous price when the card gives them, discount, coupon, pictures and every colour with its own price, plus the number of results and whether there is a next page. coupon is what the shop offers on any order to pay less than price, with its condition, such as the code in its top bar or a newsletter sign-up; it is the same for every product. A page has up to 65 products; limit says how many of them to return. refinements lists the filters of this search, to pass back as id:value. For common words, such as robe, the shop opens a category instead of results: its products are returned, redirected_to gives the page, and refinements is empty although the filters still work. An article number opens that one product. A card shows no rating, stock or delivery line, so these fields are null except for an article number. The shop has no setting for a delivery place, so ships_to is null. items is empty when the shop finds nothing. Texts are in French.

- Site: bonprix.fr
- Address: `reduck/bonprix.fr/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/search-products
```

## Input

- `query` (string, required): Words to search, best in French (veste hiver), or an article number (948966).
- `page` (integer, optional): Result page, up to 65 products each. has_next_page says when to stop.
- `sort` (string, optional): Order: relevance (the shop's default), price_asc, price_desc.
- `limit` (integer, optional): How many products of the page to return, from its top. 65 returns the whole page.
- `price_max` (integer, optional): Highest price, in whole euros, compared as price_min.
- `price_min` (integer, optional): Lowest price, in whole euros. The shop compares the prices of all the colours and sizes of a product, so the price of the colour shown can be outside the range.
- `refinements` (array, optional): Filters as id:value, from refinements of an earlier call: color:noir, size:38, category_path_ids:0,1 (women). Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required): The page of the shop that was read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price.
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The category or product page that the shop opened instead of results. Null for a page of results.
- `total_results` (integer, required): The number of products the shop counts.

## FAQ

### What does "Search bonprix.fr products" do?

Search bonprix France (bonprix.fr: fashion, lingerie, shoes, home) by free text or article number, with the shop's own sort orders, price range and filters. Returns one page of results in the shop's order: each product's link and id (Get bonprix.fr product takes both), name, the colour shown, price in euros, the struck-through price, the best price of the last 30 days and the previous price when the card gives them, discount, coupon, pictures and every colour with its own price, plus the number of results and whether there is a next page. coupon is what the shop offers on any order to pay less than price, with its condition, such as the code in its top bar or a newsletter sign-up; it is the same for every product. A page has up to 65 products; limit says how many of them to return. refinements lists the filters of this search, to pass back as id:value. For common words, such as robe, the shop opens a category instead of results: its products are returned, redirected_to gives the page, and refinements is empty although the filters still work. An article number opens that one product. A card shows no rating, stock or delivery line, so these fields are null except for an article number. The shop has no setting for a delivery place, so ships_to is null. items is empty when the shop finds nothing. Texts are in French.

### How do I automatically search bonprix.fr products on bonprix.fr?

Ask an AI agent connected to Reduck to run reduck/bonprix.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/search-products

### Is there a bonprix.fr API to search bonprix.fr products?

You do not need one. "Search bonprix.fr products" drives the real bonprix.fr pages in a browser, so it works whether or not bonprix.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, redirected_to, total_results.

### Do I need to be logged in to bonprix.fr?

No. It only uses pages of bonprix.fr that are reachable without signing in.

### Does it change anything on bonprix.fr, or only read data?

It only reads. It looks things up on bonprix.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.fr/search-products
