# Search ACE (ace.co.il) products

Automatically search ACE (ace.co.il) products on ace.co.il. Search the products of ACE Israel (ace.co.il), with the site's sort and paging. Returns each product's name, price in shekels, price before discount, badges, savings, picture and link, and the total count the site states. A search the site sends to a category page returns that category's products. An empty list means the site found no match.

- Site: ace.co.il
- Address: `reduck/ace.co.il/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ace.co.il/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ace.co.il/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional): The site shows up to 60 products a page.
- `sort` (string, optional): The site's sort options: best match (its default), price from low to high, or best sellers.
- `limit` (integer, optional): The first products of the page, in the site's order. Leave out for the whole page.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `total` (integer | null, optional)
- `message` (string | null, optional)
- `complete` (boolean, optional): False when limit left out products of the page.
- `currency` (string | null, optional)
- `site_banner` (string | null, optional)

## FAQ

### What does "Search ACE (ace.co.il) products" do?

Search the products of ACE Israel (ace.co.il), with the site's sort and paging. Returns each product's name, price in shekels, price before discount, badges, savings, picture and link, and the total count the site states. A search the site sends to a category page returns that category's products. An empty list means the site found no match.

### How do I automatically search ACE (ace.co.il) products on ace.co.il?

Ask an AI agent connected to Reduck to run reduck/ace.co.il/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ace.co.il/search-products

### Is there a ace.co.il API to search ACE (ace.co.il) products?

You do not need one. "Search ACE (ace.co.il) products" drives the real ace.co.il pages in a browser, so it works whether or not ace.co.il offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns url, page, items, total, message, complete, currency, site_banner.

### Do I need to be logged in to ace.co.il?

No. It only uses pages of ace.co.il that are reachable without signing in.

### Does it change anything on ace.co.il, or only read data?

It only reads. It looks things up on ace.co.il and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ace.co.il/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ace.co.il/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ace.co.il/search-products
