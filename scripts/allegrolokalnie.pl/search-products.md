# Search Allegro Lokalnie ads

Automatically search Allegro Lokalnie ads on allegrolokalnie.pl. Search Allegro Lokalnie (allegrolokalnie.pl), Allegro's classifieds site, by free-text query, with the site's own filters: category, sort order (newest, cheapest, most expensive), price range in zloty, item condition, offer type (buy now, classified ad, auction), free delivery with Allegro Smart, and the source of the offers (Allegro Lokalnie ads, Allegro offers, or both, the site's default). Returns one page of about 60 results: query, page, total_results, total_pages, has_next_page, currency and items (id, name, url, price, list_price, discount_label, currency, images, condition, offer_type, price_negotiable, smart, promoted, location, badges, params, auction_ends_at, auction_info, and the contract fields availability, rating, review_count, shipping_price, delivery and ships_to, which a listing card does not show and are null). Prices are in Polish zloty (PLN), text in Polish. list_price is the struck-through earlier price when the seller lowered it, and discount_label the cut as the card writes it ("-11%"). Promoted ads come first on each page, marked as such. The site shows at most 100 pages; a page past the last returns no items. When nothing matches, items is empty. url is the ad link that Get Allegro Lokalnie ad takes.

- Site: allegrolokalnie.pl
- Address: `reduck/allegrolokalnie.pl/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allegrolokalnie.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allegrolokalnie.pl/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page (about 60 ads a page; the site shows at most 100 pages). has_next_page says when to stop.
- `sort` (string, optional): Sort order: startingTime-desc (newest, the site's default), price-asc (cheapest), price-desc (most expensive).
- `source` (array, optional): Where the offers come from: lokalnie (Allegro Lokalnie ads), allegro (offers of allegro.pl shown on the site). Default: both.
- `category` (string, optional): A category as the site's path writes it, for example "elektronika" or "elektronika/telefony-i-akcesoria". Default: all categories.
- `condition` (array, optional): Item conditions to keep: nowe (new), bardzo-dobre (very good), ze-sladami-uzytkowania (with signs of use), uszkodzone (damaged), cyfrowe (digital product), kolekcjonerskie (collectible), inwestycyjne (investment product). Default: all.
- `price_max` (number, optional): Maximum price in zloty.
- `price_min` (number, optional): Minimum price in zloty.
- `offer_type` (array, optional): Offer types to keep: kup-teraz (buy now), ogloszenie (classified ad, contact the seller), licytacja (auction). Default: all.
- `free_delivery` (boolean, optional): Only offers with free delivery with Allegro Smart.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): PLN: every price is in Polish zloty.
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count of ads the page states for the search.

## FAQ

### What does "Search Allegro Lokalnie ads" do?

Search Allegro Lokalnie (allegrolokalnie.pl), Allegro's classifieds site, by free-text query, with the site's own filters: category, sort order (newest, cheapest, most expensive), price range in zloty, item condition, offer type (buy now, classified ad, auction), free delivery with Allegro Smart, and the source of the offers (Allegro Lokalnie ads, Allegro offers, or both, the site's default). Returns one page of about 60 results: query, page, total_results, total_pages, has_next_page, currency and items (id, name, url, price, list_price, discount_label, currency, images, condition, offer_type, price_negotiable, smart, promoted, location, badges, params, auction_ends_at, auction_info, and the contract fields availability, rating, review_count, shipping_price, delivery and ships_to, which a listing card does not show and are null). Prices are in Polish zloty (PLN), text in Polish. list_price is the struck-through earlier price when the seller lowered it, and discount_label the cut as the card writes it ("-11%"). Promoted ads come first on each page, marked as such. The site shows at most 100 pages; a page past the last returns no items. When nothing matches, items is empty. url is the ad link that Get Allegro Lokalnie ad takes.

### How do I automatically search Allegro Lokalnie ads on allegrolokalnie.pl?

Ask an AI agent connected to Reduck to run reduck/allegrolokalnie.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegrolokalnie.pl/search-products

### Is there a allegrolokalnie.pl API to search Allegro Lokalnie ads?

You do not need one. "Search Allegro Lokalnie ads" drives the real allegrolokalnie.pl pages in a browser, so it works whether or not allegrolokalnie.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, source, category, condition, price_max, price_min, offer_type, free_delivery.

### What does it return?

It returns url, page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to allegrolokalnie.pl?

No. It only uses pages of allegrolokalnie.pl that are reachable without signing in.

### Does it change anything on allegrolokalnie.pl, or only read data?

It only reads. It looks things up on allegrolokalnie.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allegrolokalnie.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegrolokalnie.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allegrolokalnie.pl/search-products
