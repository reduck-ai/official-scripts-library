# Search KaBuM! products

Automatically search KaBuM! products on kabum.com.br. Search KaBuM! (kabum.com.br, Brazil) by free-text query, one page of 60 products at a time, sorted as the site offers (most searched, price up, price down). Each product has its code, URL, name, the PIX price the card shows and the struck price before an offer, the discount badge, the offer campaign and its end, the installment line, pictures, stock line, rating, delivery line, seller and brand. Prices are in Brazilian reais. A query that names a category (notebook) opens that category's listing, whose products are returned. A query with no match returns an empty list.

- Site: kabum.com.br
- Address: `reduck/kabum.com.br/search-products`
- Updated: 2026-12-21 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kabum.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/search-products
```

## Input

- `query` (string, required): Free-text search query, in Portuguese as a shopper types it.
- `page` (integer, optional): Result page, of 60 products. has_next_page says when to stop.
- `sort` (string, optional): Sort order: most_searched (Mais procurados, the site's default), price (Preço crescente), -price (Preço decrescente).
- `zipCode` (string, optional): A Brazilian CEP (01310-100) to deliver to: ships_to then names it.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search KaBuM! products" do?

Search KaBuM! (kabum.com.br, Brazil) by free-text query, one page of 60 products at a time, sorted as the site offers (most searched, price up, price down). Each product has its code, URL, name, the PIX price the card shows and the struck price before an offer, the discount badge, the offer campaign and its end, the installment line, pictures, stock line, rating, delivery line, seller and brand. Prices are in Brazilian reais. A query that names a category (notebook) opens that category's listing, whose products are returned. A query with no match returns an empty list.

### How do I automatically search KaBuM! products on kabum.com.br?

Ask an AI agent connected to Reduck to run reduck/kabum.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/search-products

### Is there a kabum.com.br API to search KaBuM! products?

You do not need one. "Search KaBuM! products" drives the real kabum.com.br pages in a browser, so it works whether or not kabum.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to kabum.com.br?

No. It only uses pages of kabum.com.br that are reachable without signing in.

### Does it change anything on kabum.com.br, or only read data?

It only reads. It looks things up on kabum.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kabum.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kabum.com.br/search-products
