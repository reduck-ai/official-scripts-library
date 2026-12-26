# Search About You products

Automatically search About You products on aboutyou.de. Search the About You Germany store (aboutyou.de) by free text, in the women's, men's or kids' shop. Returns the products of the page About You opens for the search, in its order: id (for Get About You product), name, brand, link, price and price before the discount in euros, lowest price of the last 30 days, labels, picture, sizes in stock and whether it is sponsored. About You sends many searches to a brand or category page, where a sort, a price range and a sale filter apply; its plain results page offers none of them, and ignored_args then names the ones that were not applied. A search that names one product by its id returns that product. For a word it does not know, About You shows products that do not match it rather than an empty page.

- Site: aboutyou.de
- Address: `reduck/aboutyou.de/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aboutyou.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/search-products
```

## Input

- `query` (string, required): Free-text search, best in German: a product, a brand, or both.
- `sort` (string, optional): Order of the results: topseller (the default), highest_reduction, price_high, price_low or new. Only on brand and category pages.
- `limit` (integer, optional): Maximum number of products. The first 30 load at once; more take longer.
- `gender` (string, optional): The shop to search: women (female, the site's default), men (male) or kids.
- `on_sale` (boolean, optional): True for products in the sale only. Only on brand and category pages.
- `price_max` (number, optional): Maximum price in euros. Only on brand and category pages.
- `price_min` (number, optional): Minimum price in euros. Only on brand and category pages.

## Output

- `url` (string, required): The page About You opened for the search.
- `items` (array, required)
- `query` (string, required)
- `title` (string | null, required): The title of that page, for example "ADIDAS Online Shop".
- `total` (integer | null, required): The number of products the page counts. Null when it shows no count.
- `has_more` (boolean, required): True when the page has more products than items.
- `ignored_args` (array, required): The sort and filters that About You does not offer for this search, and that were not applied.

## FAQ

### What does "Search About You products" do?

Search the About You Germany store (aboutyou.de) by free text, in the women's, men's or kids' shop. Returns the products of the page About You opens for the search, in its order: id (for Get About You product), name, brand, link, price and price before the discount in euros, lowest price of the last 30 days, labels, picture, sizes in stock and whether it is sponsored. About You sends many searches to a brand or category page, where a sort, a price range and a sale filter apply; its plain results page offers none of them, and ignored_args then names the ones that were not applied. A search that names one product by its id returns that product. For a word it does not know, About You shows products that do not match it rather than an empty page.

### How do I automatically search About You products on aboutyou.de?

Ask an AI agent connected to Reduck to run reduck/aboutyou.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/search-products

### Is there a aboutyou.de API to search About You products?

You do not need one. "Search About You products" drives the real aboutyou.de pages in a browser, so it works whether or not aboutyou.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, gender, on_sale, price_max, price_min.

### What does it return?

It returns url, items, query, title, total, has_more, ignored_args.

### Do I need to be logged in to aboutyou.de?

No. It only uses pages of aboutyou.de that are reachable without signing in.

### Does it change anything on aboutyou.de, or only read data?

It only reads. It looks things up on aboutyou.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aboutyou.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aboutyou.de/search-products
