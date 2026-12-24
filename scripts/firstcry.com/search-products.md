# Search FirstCry products

Automatically search FirstCry products on firstcry.com. Search FirstCry India by free text and return the first results (about 20 products, sometimes more) as the site shows them: name, link and id (for Get FirstCry product), price and MRP in rupees, discount, Club price, rating and rating count, badges, pictures, stock line and delivery line, plus the result count the site gives. Give an Indian pincode for what FirstCry delivers there and when; without one, FirstCry can show the dates of a pincode of its own, which each product names. FirstCry can answer a search with a category page (diapers goes to Baby Diapers): the products of that page are returned, with its URL. A query that matches nothing still lists popular products; a pincode FirstCry does not deliver to gives an empty list.

- Site: firstcry.com
- Address: `reduck/firstcry.com/search-products`
- Updated: 2026-12-23 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/firstcry.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/firstcry.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "lego car".
- `zipCode` (string, optional): The Indian pincode to deliver to, e.g. "560001". The list then holds what FirstCry delivers there, with its delivery dates.

## Output

- `url` (string, required): The page FirstCry answered with: the search, or a category it sent the search to.
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required): True when the result count is above the products returned.
- `total_results` (integer | null, required): The item count the page shows next to its title.
- `title` (string | null, optional)

## FAQ

### What does "Search FirstCry products" do?

Search FirstCry India by free text and return the first results (about 20 products, sometimes more) as the site shows them: name, link and id (for Get FirstCry product), price and MRP in rupees, discount, Club price, rating and rating count, badges, pictures, stock line and delivery line, plus the result count the site gives. Give an Indian pincode for what FirstCry delivers there and when; without one, FirstCry can show the dates of a pincode of its own, which each product names. FirstCry can answer a search with a category page (diapers goes to Baby Diapers): the products of that page are returned, with its URL. A query that matches nothing still lists popular products; a pincode FirstCry does not deliver to gives an empty list.

### How do I automatically search FirstCry products on firstcry.com?

Ask an AI agent connected to Reduck to run reduck/firstcry.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/firstcry.com/search-products

### Is there a firstcry.com API to search FirstCry products?

You do not need one. "Search FirstCry products" drives the real firstcry.com pages in a browser, so it works whether or not firstcry.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: zipCode.

### What does it return?

It returns url, items, query, title, currency, has_next_page, total_results.

### Do I need to be logged in to firstcry.com?

No. It only uses pages of firstcry.com that are reachable without signing in.

### Does it change anything on firstcry.com, or only read data?

It only reads. It looks things up on firstcry.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/firstcry.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/firstcry.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/firstcry.com/search-products
