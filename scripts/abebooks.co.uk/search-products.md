# Search AbeBooks UK listings

Automatically search AbeBooks UK listings on abebooks.co.uk. Search AbeBooks.co.uk by keywords, title, author or ISBN, with the site's sort orders and filters (condition, binding, first edition, signed, dust jacket, seller pictures, print on demand, product type, language, price range). Returns one page of 30 listings: each listing is one copy offered by one seller, with its id, URL, name, author, publisher line, ISBN, price in pounds sterling, the seller's sale (original price and discount) and offer when the card shows one (coupon, never taken off price), condition, quantity available, shipping price, the "Ships from/within ..." line and its destination for the chosen country (United Kingdom by default), seller name, URL and rating, the seller's description, and its picture. A listing that does not ship to the country says so in delivery, with no shipping price. Listings carry no product rating. has_next_page is false on the last page; a search with no match returns an empty list.

- Site: abebooks.co.uk
- Address: `reduck/abebooks.co.uk/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abebooks.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/search-products
```

## Input

- `query` (string, required): Keywords, title, author or ISBN.
- `page` (integer, optional): Result page, 30 listings a page.
- `sort` (integer, optional): Sort order: 20 relevance, 2 lowest price, 1 highest price, 17 lowest total price (with shipping), 0 most recently listed, 15 seller rating, 5 author A-Z, 4 author Z-A, 7 title A-Z, 6 title Z-A, 19 year of publication ascending, 18 descending.
- `signed` (boolean, optional)
- `binding` (string, optional): h hardcover, s softcover.
- `country` (string, optional): Shipping destination, as a two-letter country code (GB, IE, US): shipping prices and ships_to are for it. Omit for the United Kingdom.
- `ship_to` (string, optional): The same destination as the site's own three-letter code (GBR, IRL, USA). Used when country is not given.
- `language` (string, optional): Language code as the site writes it, for example ENG, FRA, DEU, ITA, SPA.
- `condition` (string, optional): Condition filter, as the site writes it: "new", "an fine nf" (as new, fine or near fine), "vg good" (very good or good), "fair poor", "uns" (as described).
- `price_max` (number, optional): Maximum price in pounds sterling.
- `price_min` (number, optional): Minimum price in pounds sterling.
- `dust_jacket` (boolean, optional)
- `product_type` (string, optional): Books, magazines, comics, sheet music, art, photographs, maps, manuscripts.
- `first_edition` (boolean, optional)
- `seller_images` (boolean, optional): Only listings with the seller's own pictures.
- `exclude_print_on_demand` (boolean, optional)

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `ship_to` (string, optional): The site's code of the destination that was set.
- `total_results` (string | null, optional): The count as the page writes it, for example "Over 900,000 results".

## FAQ

### What does "Search AbeBooks UK listings" do?

Search AbeBooks.co.uk by keywords, title, author or ISBN, with the site's sort orders and filters (condition, binding, first edition, signed, dust jacket, seller pictures, print on demand, product type, language, price range). Returns one page of 30 listings: each listing is one copy offered by one seller, with its id, URL, name, author, publisher line, ISBN, price in pounds sterling, the seller's sale (original price and discount) and offer when the card shows one (coupon, never taken off price), condition, quantity available, shipping price, the "Ships from/within ..." line and its destination for the chosen country (United Kingdom by default), seller name, URL and rating, the seller's description, and its picture. A listing that does not ship to the country says so in delivery, with no shipping price. Listings carry no product rating. has_next_page is false on the last page; a search with no match returns an empty list.

### How do I automatically search AbeBooks UK listings on abebooks.co.uk?

Ask an AI agent connected to Reduck to run reduck/abebooks.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/search-products

### Is there a abebooks.co.uk API to search AbeBooks UK listings?

You do not need one. "Search AbeBooks UK listings" drives the real abebooks.co.uk pages in a browser, so it works whether or not abebooks.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, signed, binding, country, ship_to, language, condition, price_max, price_min, dust_jacket, product_type, first_edition, seller_images, exclude_print_on_demand.

### What does it return?

It returns url, page, items, query, ship_to, currency, has_next_page, total_results.

### Do I need to be logged in to abebooks.co.uk?

No. It only uses pages of abebooks.co.uk that are reachable without signing in.

### Does it change anything on abebooks.co.uk, or only read data?

It only reads. It looks things up on abebooks.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abebooks.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abebooks.co.uk/search-products
