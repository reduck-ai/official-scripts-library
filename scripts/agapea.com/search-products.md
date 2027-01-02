# Search Agapea products

Automatically search Agapea products on agapea.com. Search Agapea (agapea.com), a Spanish bookshop, by words, title, author or ISBN, one page of up to 20 results at a time. Each result gives its ISBN or article number, URL, name, author, publisher, pages, price and the struck-through price before the discount in euros, picture, and the delivery time or the stock line of its card ("Entrega: 24 a 48 h", "EN PREVENTA", "Título sin existencias"). An ISBN opens its product directly: that product is then the only result. A search with no match returns an empty list with the message the page shows, and a page past the last one returns an empty list. The site offers no sort and no filter. Results show no rating, delivery cost or place, and are the same for every place: Get Agapea product gives these, for a postcode or a country too.

- Site: agapea.com
- Address: `reduck/agapea.com/search-products`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agapea.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agapea.com/search-products
```

## Input

- `query` (string, required): Words of the title, an author or an ISBN.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.

## Output

- `url` (string, required): The page that answered: a product page when the search opened one.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `message` (string | null, required): What the page says when it has no result.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page shows. Null past the last page.

## FAQ

### What does "Search Agapea products" do?

Search Agapea (agapea.com), a Spanish bookshop, by words, title, author or ISBN, one page of up to 20 results at a time. Each result gives its ISBN or article number, URL, name, author, publisher, pages, price and the struck-through price before the discount in euros, picture, and the delivery time or the stock line of its card ("Entrega: 24 a 48 h", "EN PREVENTA", "Título sin existencias"). An ISBN opens its product directly: that product is then the only result. A search with no match returns an empty list with the message the page shows, and a page past the last one returns an empty list. The site offers no sort and no filter. Results show no rating, delivery cost or place, and are the same for every place: Get Agapea product gives these, for a postcode or a country too.

### How do I automatically search Agapea products on agapea.com?

Ask an AI agent connected to Reduck to run reduck/agapea.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agapea.com/search-products

### Is there a agapea.com API to search Agapea products?

You do not need one. "Search Agapea products" drives the real agapea.com pages in a browser, so it works whether or not agapea.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, message, has_next_page, total_results.

### Do I need to be logged in to agapea.com?

No. It only uses pages of agapea.com that are reachable without signing in.

### Does it change anything on agapea.com, or only read data?

It only reads. It looks things up on agapea.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agapea.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agapea.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agapea.com/search-products
