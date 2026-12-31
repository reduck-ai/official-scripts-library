# Search Centauro products

Automatically search Centauro products on centauro.com.br. Search centauro.com.br, the Brazilian sports store, by free text, with its sort order and the filters of its left column. Returns one page of 36 results: each product with its Pix price as the card shows it first, its card price and installments, the price before the discount, the discount, badges, seller, pictures and rating, plus the total pages and the filters the page offers with the value to pass back in filters. A search with no match returns an empty list. Prices are in Brazilian reais.

- Site: centauro.com.br
- Address: `reduck/centauro.com.br/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/centauro.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "tenis nike".
- `page` (integer, optional): Result page, 36 results each.
- `sort` (string, optional): Relevance (Relevância), AscPrice (Menor preço) or DescPrice (Maior preço).
- `filters` (array, optional): Filters of the left column, each as the value returned in filters[].values[].value, e.g. "marca:nike" or "genero:feminino". All apply.
- `zipCode` (string, optional): A Brazilian CEP (01310-100), as the site's header picker ("Informe seu CEP") takes it: ships_to names its address. The results and the cards are the same for every CEP.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Centauro products" do?

Search centauro.com.br, the Brazilian sports store, by free text, with its sort order and the filters of its left column. Returns one page of 36 results: each product with its Pix price as the card shows it first, its card price and installments, the price before the discount, the discount, badges, seller, pictures and rating, plus the total pages and the filters the page offers with the value to pass back in filters. A search with no match returns an empty list. Prices are in Brazilian reais.

### How do I automatically search Centauro products on centauro.com.br?

Ask an AI agent connected to Reduck to run reduck/centauro.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/search-products

### Is there a centauro.com.br API to search Centauro products?

You do not need one. "Search Centauro products" drives the real centauro.com.br pages in a browser, so it works whether or not centauro.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, currency, total_pages, has_next_page.

### Do I need to be logged in to centauro.com.br?

No. It only uses pages of centauro.com.br that are reachable without signing in.

### Does it change anything on centauro.com.br, or only read data?

It only reads. It looks things up on centauro.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/centauro.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/centauro.com.br/search-products
