# Search cel.ro products

Automatically search cel.ro products on cel.ro. Search cel.ro, the Romanian marketplace, by free text, with its sort orders, one page of up to 60 results at a time. Each result has its id, name, URL, price in lei (RON), price text, picture, stock line as the card writes it ("In stoc furnizor", "Stoc limitat", "Stoc: intreaba"), seller and its line ("Vandut de CEL.RO", "Vandut de partener CEL.ro"), the card's badges and its free-delivery stamp. has_next_page says when to stop. A search with no match returns an empty list. cel.ro shows no rating, condition or delivery place on its cards: those fields are null.

- Site: cel.ro
- Address: `reduck/cel.ro/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cel.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cel.ro/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page.
- `sort` (string, optional): Sort order, as cel.ro's "Sorteaza dupa" list: relevance (Relevanta), best_selling (Vandute), most_viewed (Vazute), price_asc (Pret), price_desc (Pret descrescator), newest (Noutati).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): RON: cel.ro shows every price in lei.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search cel.ro products" do?

Search cel.ro, the Romanian marketplace, by free text, with its sort orders, one page of up to 60 results at a time. Each result has its id, name, URL, price in lei (RON), price text, picture, stock line as the card writes it ("In stoc furnizor", "Stoc limitat", "Stoc: intreaba"), seller and its line ("Vandut de CEL.RO", "Vandut de partener CEL.ro"), the card's badges and its free-delivery stamp. has_next_page says when to stop. A search with no match returns an empty list. cel.ro shows no rating, condition or delivery place on its cards: those fields are null.

### How do I automatically search cel.ro products on cel.ro?

Ask an AI agent connected to Reduck to run reduck/cel.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cel.ro/search-products

### Is there a cel.ro API to search cel.ro products?

You do not need one. "Search cel.ro products" drives the real cel.ro pages in a browser, so it works whether or not cel.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to cel.ro?

No. It only uses pages of cel.ro that are reachable without signing in.

### Does it change anything on cel.ro, or only read data?

It only reads. It looks things up on cel.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cel.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cel.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cel.ro/search-products
