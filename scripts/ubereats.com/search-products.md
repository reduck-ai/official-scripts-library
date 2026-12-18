# Search Uber Eats UK

Automatically search Uber Eats UK on ubereats.com. Search Uber Eats in the United Kingdom for restaurants and shops that deliver to an address, as the search page lists them: each store's name, link, picture, delivery time, delivery fee, rating and rating count, and its offer badges ("Buy 1, get 1", "£5 off £35+"). Stores carry no single price, so price is null. Returns the result count the page states. Fails with cause "blocked" when Uber Eats refuses the browser.

- Site: ubereats.com
- Address: `reduck/ubereats.com/search-products`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ubereats.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ubereats.com/search-products
```

## Input

- `query` (string, required): What to search, as typed in the search box (a dish, a cuisine, a store).
- `limit` (integer, optional): Maximum number of stores to return, from the first page of results (up to 80).
- `address` (string, optional): The UK delivery address or postcode the results are for.

## Output

- `items` (array, required)
- `currency` (string | null, required)
- `query` (string, optional)
- `address` (string | null, optional)
- `has_more` (boolean, optional)
- `total_results` (string | null, optional): The count the page states, as it writes it ("493 results").

## FAQ

### What does "Search Uber Eats UK" do?

Search Uber Eats in the United Kingdom for restaurants and shops that deliver to an address, as the search page lists them: each store's name, link, picture, delivery time, delivery fee, rating and rating count, and its offer badges ("Buy 1, get 1", "£5 off £35+"). Stores carry no single price, so price is null. Returns the result count the page states. Fails with cause "blocked" when Uber Eats refuses the browser.

### How do I automatically search Uber Eats UK on ubereats.com?

Ask an AI agent connected to Reduck to run reduck/ubereats.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ubereats.com/search-products

### Is there a ubereats.com API to search Uber Eats UK?

You do not need one. "Search Uber Eats UK" drives the real ubereats.com pages in a browser, so it works whether or not ubereats.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit, address.

### What does it return?

It returns items, query, address, currency, has_more, total_results.

### Do I need to be logged in to ubereats.com?

No. It only uses pages of ubereats.com that are reachable without signing in.

### Does it change anything on ubereats.com, or only read data?

It only reads. It looks things up on ubereats.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ubereats.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ubereats.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ubereats.com/search-products
