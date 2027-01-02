# Search Biblio books

Automatically search Biblio books on biblio.com. Search Biblio, the independent booksellers' marketplace, by keyword, title, author or ISBN, with Biblio's filters (condition, binding, first edition, signed, dust jacket, seller photos, discount books, free shipping, top sellers) and sort. Returns one page of 20 listings: each copy offered by one bookseller, with its price, struck-through price and saving when discounted, shipping price and the country it ships to, condition, binding, edition, ISBN, quantity, seller, seller location and seller rating, picture and description. Prices are in the currency the site shows (US dollars by default). Shipping is for the country Biblio detects from the browser's address. An empty list means Biblio found no match.

- Site: biblio.com
- Address: `reduck/biblio.com/search-products`
- Updated: 2027-01-02 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biblio.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biblio.com/search-products
```

## Input

- `query` (string, required): Keywords, title, author or ISBN. An ISBN returns every copy Biblio lists for it.
- `page` (integer, optional): Result page, 20 listings a page. has_next_page says when to stop.
- `sort` (string, optional): relevance (default), priceasc (lowest price first), pricedesc, authorasc, authordesc, titleasc, titledesc, iddesc (most recently added).
- `signed` (boolean, optional): Only signed copies.
- `binding` (string, optional): Keep only this binding.
- `country` (string, optional): The ship-to country, as a country code (NZ, GB), from Biblio's ship-to list. Shipping prices and lines are for it. Default: the country Biblio detects from the browser's address.
- `condition` (string, optional): Keep only copies in this condition or better.
- `dust_jacket` (boolean, optional): Only copies with a dust jacket.
- `with_photos` (boolean, optional): Only copies with bookseller-supplied photos.
- `discount_only` (boolean, optional): Only specials and discounted copies (Biblio's Discount books filter).
- `first_edition` (boolean, optional): Only first editions.
- `free_shipping` (boolean, optional): Only copies with free shipping.
- `top_sellers_only` (boolean, optional): Only copies from Biblio Top Sellers.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `currency` (string | null, optional)
- `ships_to` (string | null, optional): The ship-to country Biblio's preferences show, as it names it.

## FAQ

### What does "Search Biblio books" do?

Search Biblio, the independent booksellers' marketplace, by keyword, title, author or ISBN, with Biblio's filters (condition, binding, first edition, signed, dust jacket, seller photos, discount books, free shipping, top sellers) and sort. Returns one page of 20 listings: each copy offered by one bookseller, with its price, struck-through price and saving when discounted, shipping price and the country it ships to, condition, binding, edition, ISBN, quantity, seller, seller location and seller rating, picture and description. Prices are in the currency the site shows (US dollars by default). Shipping is for the country Biblio detects from the browser's address. An empty list means Biblio found no match.

### How do I automatically search Biblio books on biblio.com?

Ask an AI agent connected to Reduck to run reduck/biblio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biblio.com/search-products

### Is there a biblio.com API to search Biblio books?

You do not need one. "Search Biblio books" drives the real biblio.com pages in a browser, so it works whether or not biblio.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, signed, binding, country, condition, dust_jacket, with_photos, discount_only, first_edition, free_shipping, top_sellers_only.

### What does it return?

It returns url, page, items, query, currency, ships_to, has_next_page.

### Do I need to be logged in to biblio.com?

No. It only uses pages of biblio.com that are reachable without signing in.

### Does it change anything on biblio.com, or only read data?

It only reads. It looks things up on biblio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biblio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biblio.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biblio.com/search-products
