# Search RTV EURO AGD products

Automatically search RTV EURO AGD products on euro.com.pl. Search euro.com.pl (RTV EURO AGD, Poland) by free text, with the shop's sort and paging. Returns one page of up to 20 products as the page shows them: name, URL, catalogue number (id), price in PLN, the price label (for example "Z KODEM -300 zł"), the price without the code and the voucher line when the price needs a code, the manufacturer's suggested price, the lowest price of the last 30 days, rating, review count, picture, badges, variants, promotions, availability and delivery lines in Polish. Many searches open a category page of the shop instead of a results page: the products of that page are returned and url says which page it is. total is the count the page states; has_next_page is false on the last page. A page past the last one returns no items.

- Site: euro.com.pl
- Address: `reduck/euro.com.pl/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euro.com.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/search-products
```

## Input

- `query` (string, required): Free-text search, in Polish or by brand and model, e.g. "pralka" or "iphone 15".
- `page` (integer, optional): Result page, 20 products a page. has_next_page says when to stop.
- `sort` (string, optional): The shop's sort: popularity (Popularność, the default), brand_asc / brand_desc (Marka A-Z / Z-A), price_asc (Od najtańszego), price_desc (Od najdroższego), rating (Najlepiej oceniane), review_count (Liczba opinii), views (Oglądalność).

## Output

- `url` (string, required): The page the shop answered with: a results page or a category page.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): PLN: every price of the result.
- `has_next_page` (boolean, required)
- `title` (string | null, optional): The heading of that page, e.g. "Pralki" or "Wyniki wyszukiwania".
- `total` (integer | null, optional): The product count the page states.

## FAQ

### What does "Search RTV EURO AGD products" do?

Search euro.com.pl (RTV EURO AGD, Poland) by free text, with the shop's sort and paging. Returns one page of up to 20 products as the page shows them: name, URL, catalogue number (id), price in PLN, the price label (for example "Z KODEM -300 zł"), the price without the code and the voucher line when the price needs a code, the manufacturer's suggested price, the lowest price of the last 30 days, rating, review count, picture, badges, variants, promotions, availability and delivery lines in Polish. Many searches open a category page of the shop instead of a results page: the products of that page are returned and url says which page it is. total is the count the page states; has_next_page is false on the last page. A page past the last one returns no items.

### How do I automatically search RTV EURO AGD products on euro.com.pl?

Ask an AI agent connected to Reduck to run reduck/euro.com.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/search-products

### Is there a euro.com.pl API to search RTV EURO AGD products?

You do not need one. "Search RTV EURO AGD products" drives the real euro.com.pl pages in a browser, so it works whether or not euro.com.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, title, total, currency, has_next_page.

### Do I need to be logged in to euro.com.pl?

No. It only uses pages of euro.com.pl that are reachable without signing in.

### Does it change anything on euro.com.pl, or only read data?

It only reads. It looks things up on euro.com.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euro.com.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euro.com.pl/search-products
