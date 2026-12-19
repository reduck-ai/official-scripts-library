# Search Beliani.be products

Automatically search Beliani.be products on beliani.be. Search the Belgian Beliani shop (beliani.be, in Dutch) by free text. Returns the result count Beliani gives, the similar searches it suggests, and the products the results page draws first (about 12): name, URL, price in euros (the lowest size after "vanaf" when the card groups sizes), struck-through price, pictures, stars and review count, stock line, badge, colours and sizes. complete is false when Beliani counts more results than the page draws. A search that matches nothing returns an empty list with total 0: Beliani matches product and collection names (BLAGNAC, fluweel), and often nothing for a plain word such as "lamp". When Beliani refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: beliani.be
- Address: `reduck/beliani.be/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beliani.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beliani.be/search-products
```

## Input

- `query` (string, required): Free-text search, in Dutch, as typed in Beliani's search box.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products that match, as the site counts them.
- `currency` (string, required)
- `complete` (boolean, optional): False when the page drew fewer cards than total: Beliani loads the rest as the shopper scrolls.
- `suggestions` (array, optional)

## FAQ

### What does "Search Beliani.be products" do?

Search the Belgian Beliani shop (beliani.be, in Dutch) by free text. Returns the result count Beliani gives, the similar searches it suggests, and the products the results page draws first (about 12): name, URL, price in euros (the lowest size after "vanaf" when the card groups sizes), struck-through price, pictures, stars and review count, stock line, badge, colours and sizes. complete is false when Beliani counts more results than the page draws. A search that matches nothing returns an empty list with total 0: Beliani matches product and collection names (BLAGNAC, fluweel), and often nothing for a plain word such as "lamp". When Beliani refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Beliani.be products on beliani.be?

Ask an AI agent connected to Reduck to run reduck/beliani.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beliani.be/search-products

### Is there a beliani.be API to search Beliani.be products?

You do not need one. "Search Beliani.be products" drives the real beliani.be pages in a browser, so it works whether or not beliani.be offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, total, complete, currency, suggestions.

### Do I need to be logged in to beliani.be?

No. It only uses pages of beliani.be that are reachable without signing in.

### Does it change anything on beliani.be, or only read data?

It only reads. It looks things up on beliani.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beliani.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beliani.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beliani.be/search-products
