# Search Leroy Merlin Brazil products

Automatically search Leroy Merlin Brazil products on leroymerlin.com.br. Search leroymerlin.com.br by free-text query, with the site's sort order (relevance, lowest or highest price), one page at a time of 36 products. Returns the page number, the page count, has_next_page, the result count the site shows, the price region the site applied (it picks it from the browser's address), and for each product its code, link, short and full name, brand, price and struck-through price in reais, the offer badge, the payment condition of the price, the installments line, sellers, picture, rating and review count. Like the site, the search lists only products in stock in that region. Pass the link or the code to Get Leroy Merlin Brazil product. A search that matches nothing returns an empty list. Texts are in Portuguese.

- Site: leroymerlin.com.br
- Address: `reduck/leroymerlin.com.br/search-products`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, for example furadeira.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: Mais relevantes, Menor preço or Maior preço.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): BRL.
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `region` (string | null, optional): The price region of the site the prices are for, as the site names it in its data (grande_sao_paulo is São Paulo e Região).
- `total_results` (integer | null, optional): The count the site shows ("392 Resultados").

## FAQ

### What does "Search Leroy Merlin Brazil products" do?

Search leroymerlin.com.br by free-text query, with the site's sort order (relevance, lowest or highest price), one page at a time of 36 products. Returns the page number, the page count, has_next_page, the result count the site shows, the price region the site applied (it picks it from the browser's address), and for each product its code, link, short and full name, brand, price and struck-through price in reais, the offer badge, the payment condition of the price, the installments line, sellers, picture, rating and review count. Like the site, the search lists only products in stock in that region. Pass the link or the code to Get Leroy Merlin Brazil product. A search that matches nothing returns an empty list. Texts are in Portuguese.

### How do I automatically search Leroy Merlin Brazil products on leroymerlin.com.br?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/search-products

### Is there a leroymerlin.com.br API to search Leroy Merlin Brazil products?

You do not need one. "Search Leroy Merlin Brazil products" drives the real leroymerlin.com.br pages in a browser, so it works whether or not leroymerlin.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, sort, items, query, region, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to leroymerlin.com.br?

No. It only uses pages of leroymerlin.com.br that are reachable without signing in.

### Does it change anything on leroymerlin.com.br, or only read data?

It only reads. It looks things up on leroymerlin.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.com.br/search-products
