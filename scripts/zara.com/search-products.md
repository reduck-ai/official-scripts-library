# Search Zara products

Automatically search Zara products on zara.com. Search the products of the Zara France store (zara.com/fr) by words, in one section such as woman, man or kid. Gives 36 results for each page, one for each colour of a product, in the order of the site: the product id, name, colour, link, price and old price in euros, image, and each size with its offerId and stock state. Use nextCursor to get the next page; a cursor after the last page gives an empty list. When no product matches the words, the site shows related products: then provider is Embeddings and searchPass is null.

- Site: zara.com
- Address: `reduck/zara.com/search-products`
- Updated: 2026-11-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zara.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zara.com/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the search box of the site.
- `cursor` (string, optional): nextCursor of the previous page, to get the next page of results.
- `section` (string, optional): Store section to search in, such as woman, man or kid. Leave it out to let the site choose (it searches the woman section).

## Output

- `query` (string, required)
- `total` (integer | null, required): Number of results the site gives for the search.
- `section` (string | null, required): Section the site searched in.
- `currency` (string, required): Currency of the prices, as an ISO code (euro).
- `products` (array, required): Results in the order of the page, one per colour of a product, 36 per page.
- `provider` (string | null, required): Search engine the site used for this answer, as the site names it. The value Embeddings means that no product matched the words and the site shows related products.
- `nextCursor` (string | null, required): Pass it as cursor to get the next page, or null on the last page.
- `searchPass` (string | null, required): How the words matched, as the site gives it, or null when the site shows related products.

## FAQ

### What does "Search Zara products" do?

Search the products of the Zara France store (zara.com/fr) by words, in one section such as woman, man or kid. Gives 36 results for each page, one for each colour of a product, in the order of the site: the product id, name, colour, link, price and old price in euros, image, and each size with its offerId and stock state. Use nextCursor to get the next page; a cursor after the last page gives an empty list. When no product matches the words, the site shows related products: then provider is Embeddings and searchPass is null.

### How do I automatically search Zara products on zara.com?

Ask an AI agent connected to Reduck to run reduck/zara.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zara.com/search-products

### Is there a zara.com API to search Zara products?

You do not need one. "Search Zara products" drives the real zara.com pages in a browser, so it works whether or not zara.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: cursor, section.

### What does it return?

It returns query, total, section, currency, products, provider, nextCursor, searchPass.

### Do I need to be logged in to zara.com?

No. It only uses pages of zara.com that are reachable without signing in.

### Does it change anything on zara.com, or only read data?

It only reads. It looks things up on zara.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zara.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zara.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zara.com/search-products
