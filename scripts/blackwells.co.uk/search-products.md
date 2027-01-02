# Search Blackwell's products

Automatically search Blackwell's products on blackwells.co.uk. Search Blackwell's (blackwells.co.uk), the UK bookshop, by title, author, keyword or ISBN, with the site's filters: format, price range, publication year, and its sort orders. Returns one page of results: for each book its id (ISBN or the shop's own number), name, author, format, publication date, price, recommended retail price struck through (RRP), saving, currency, cover and delivery line. A book the shop lists but cannot sell has a null price and no buy button; availability gives the words of its card on it, when it has some. Pass next_page back as page for more; the site stops serving results before the end of a very long list and then answers an empty page. A search for one ISBN gives that one book. An empty items list means that the shop found nothing. Blackwell's sets the delivery country and the currency from where the browser is, and its prices include delivery there; ships_to names that place.

- Site: blackwells.co.uk
- Address: `reduck/blackwells.co.uk/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blackwells.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/search-products
```

## Input

- `query` (string, required): A title, an author, a keyword or an ISBN.
- `page` (integer, optional): Page of results, from 1.
- `sort` (string, optional): Sort order: title, publication date, price, publisher or author, ascending (Asc) or descending (Desc), or Bestselling. Omit for the site's own order (relevance). PriceAsc puts books without a price first.
- `limit` (integer, optional): Results in a page. Keep the same limit from one page to the next.
- `format` (string, optional): Format: BP paperback, BH hardback, M* audio, RB rare book. Omit for all.
- `year_max` (integer, optional): Published in this year or earlier.
- `year_min` (integer, optional): Published in this year or later.
- `price_max` (number, optional): Maximum price in pounds, whatever currency the page shows.
- `price_min` (number, optional): Minimum price in pounds, whatever currency the page shows.

## Output

- `url` (string, required): The page read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `next_page` (integer | null, optional): The page to ask for next. Null on the last one.
- `total_results` (integer | null, optional): The count the page shows, 5000 at most. Null when the site opened the page of one book in place of a list.

## FAQ

### What does "Search Blackwell's products" do?

Search Blackwell's (blackwells.co.uk), the UK bookshop, by title, author, keyword or ISBN, with the site's filters: format, price range, publication year, and its sort orders. Returns one page of results: for each book its id (ISBN or the shop's own number), name, author, format, publication date, price, recommended retail price struck through (RRP), saving, currency, cover and delivery line. A book the shop lists but cannot sell has a null price and no buy button; availability gives the words of its card on it, when it has some. Pass next_page back as page for more; the site stops serving results before the end of a very long list and then answers an empty page. A search for one ISBN gives that one book. An empty items list means that the shop found nothing. Blackwell's sets the delivery country and the currency from where the browser is, and its prices include delivery there; ships_to names that place.

### How do I automatically search Blackwell's products on blackwells.co.uk?

Ask an AI agent connected to Reduck to run reduck/blackwells.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/search-products

### Is there a blackwells.co.uk API to search Blackwell's products?

You do not need one. "Search Blackwell's products" drives the real blackwells.co.uk pages in a browser, so it works whether or not blackwells.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, format, year_max, year_min, price_max, price_min.

### What does it return?

It returns url, page, items, query, next_page, total_results.

### Do I need to be logged in to blackwells.co.uk?

No. It only uses pages of blackwells.co.uk that are reachable without signing in.

### Does it change anything on blackwells.co.uk, or only read data?

It only reads. It looks things up on blackwells.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blackwells.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blackwells.co.uk/search-products
