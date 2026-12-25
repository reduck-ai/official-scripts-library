# Search Breuninger products

Automatically search Breuninger products on breuninger.com. Search the catalogue of Breuninger (breuninger.com: fashion, shoes, beauty, home) by keywords, with the site's sort orders, a price range and its filter panel (target group, size, product type, brand, color, material, sale and the others it offers). Returns one page of up to 96 products and the number that match: for each, its product id and link (both taken by Get Breuninger product), name, brand, color, price and price before the discount, the price lines and labels of its card, picture, available sizes and the other colors with their price. When a product has several prices, price is the lowest one and price_text says so ("ab 89,99 €"). A search for a brand opens the brand's page, and a search for an article number opens that product: the run returns what that page sells, and url says which page answered. country searches the store of another country that Breuninger delivers to, with its prices, currency and language; the filter keys are then in that store's language. Set include_filters to get the filters of the page, each with the text to pass back in filters. A search with no match, an unknown filter value or a page past the last one returns an empty list and the site's message; an unknown filter key is refused with the list of the keys. Breuninger shows no customer ratings, and its result cards show no delivery line: those fields are null.

- Site: breuninger.com
- Address: `reduck/breuninger.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/breuninger.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/breuninger.com/search-products
```

## Input

- `query` (string, required): Keywords, a brand or an article number. The site takes up to 50 characters.
- `page` (integer, optional): Result page, of up to 96 products. has_next_page says when to stop.
- `sort` (string, optional): Sort order: popular (the site's default), newest, price_asc (lowest price first), price_desc (highest price first).
- `limit` (integer, optional): Return only the first products of the page. All of them when omitted.
- `country` (string, optional): Country to deliver to, as a code (DE, the default, AT, CH, PL, NL, BE, LU, ES, IT, CZ, DK, SE, RO, FI, SI, EE, LV, LT, IE, PT, GR, HR, BG or SK).
- `filters` (array, optional): Filters of the site as key=value, for example marke=adidas-originals, zielgruppe=damen, groesse=38, farbe=schwarz or sale=sale. include_filters gives the ones a search offers. Values of one key are alternatives; different keys all apply.
- `price_max` (integer, optional): Maximum price, in the currency of the store (euros in Germany).
- `price_min` (integer, optional): Minimum price, in the currency of the store (euros in Germany).
- `include_filters` (boolean, optional): Also return the filters that the page offers, with their values.

## Output

- `url` (string, required): The page that answered: the search, or the brand or product page that the site opened instead.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products that match, as the page shows it.
- `filters` (array | null, required): The filters of the page. Null unless include_filters is set.
- `message` (string | null, required): What the site says when nothing matches. Null when there are results.
- `ships_to` (string | null, required): The country of delivery, as the site's picker names it (Deutschland).
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Breuninger products" do?

Search the catalogue of Breuninger (breuninger.com: fashion, shoes, beauty, home) by keywords, with the site's sort orders, a price range and its filter panel (target group, size, product type, brand, color, material, sale and the others it offers). Returns one page of up to 96 products and the number that match: for each, its product id and link (both taken by Get Breuninger product), name, brand, color, price and price before the discount, the price lines and labels of its card, picture, available sizes and the other colors with their price. When a product has several prices, price is the lowest one and price_text says so ("ab 89,99 €"). A search for a brand opens the brand's page, and a search for an article number opens that product: the run returns what that page sells, and url says which page answered. country searches the store of another country that Breuninger delivers to, with its prices, currency and language; the filter keys are then in that store's language. Set include_filters to get the filters of the page, each with the text to pass back in filters. A search with no match, an unknown filter value or a page past the last one returns an empty list and the site's message; an unknown filter key is refused with the list of the keys. Breuninger shows no customer ratings, and its result cards show no delivery line: those fields are null.

### How do I automatically search Breuninger products on breuninger.com?

Ask an AI agent connected to Reduck to run reduck/breuninger.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breuninger.com/search-products

### Is there a breuninger.com API to search Breuninger products?

You do not need one. "Search Breuninger products" drives the real breuninger.com pages in a browser, so it works whether or not breuninger.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, price_max, price_min, include_filters.

### What does it return?

It returns url, page, items, query, total, filters, message, ships_to, has_next_page.

### Do I need to be logged in to breuninger.com?

No. It only uses pages of breuninger.com that are reachable without signing in.

### Does it change anything on breuninger.com, or only read data?

It only reads. It looks things up on breuninger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/breuninger.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breuninger.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/breuninger.com/search-products
