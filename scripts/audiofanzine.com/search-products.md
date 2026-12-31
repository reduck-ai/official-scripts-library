# Search Audiofanzine ads

Automatically search Audiofanzine ads on audiofanzine.com. Search the classified ads of Audiofanzine (fr.audiofanzine.com, France), used music gear and shops' B-stock, with the site's own filters: words, category or brand, price range, kind of seller, kind of ad, place and distance, and its sort orders. Returns one page of up to 30 ads: id, link, title, price in euros and the price before the seller lowered it, price with the site's buyer protection, condition, delivery line, seller with their rating, city and country, distance, picture and date. Without ad_type, only ads that sell are returned; a wanted ad often shows no price. With a postcode or a country, the ads are those near that place, plus those that can be delivered unless include_deliverable is false. The site shows no delivery price. categories gives the ids to pass back as category. A search with no match, or a page past the last one, returns an empty list.

- Site: audiofanzine.com
- Address: `reduck/audiofanzine.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audiofanzine.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/search-products
```

## Input

- `page` (integer, optional): Result page, 30 ads a page.
- `sort` (string, optional): Result order. price_drop keeps only the ads whose seller lowered the price, newest first.
- `limit` (integer, optional): Return at most this many ads of the page.
- `query` (string, optional): Words to search, for example "roland juno". Omit to list every ad.
- `radius` (integer, optional): Distance from zipCode in km. The site proposes 100.
- `ad_type` (string, optional): Ads that sell, ads of people looking for an item, ads that accept an exchange, or all.
- `country` (string, optional): Country code of the shopper, for example BE. Alone, it stands for the whole country.
- `zipCode` (string, optional): Postcode of the shopper, for example 69003. It is French unless country says otherwise.
- `category` (string, optional): A category id from categories of an earlier answer, for example guitare; a brand (fender) or both (guitare/fender) work too.
- `maxPrice` (number, optional): Highest price in euros.
- `minPrice` (number, optional): Lowest price in euros.
- `seller_type` (array, optional): Only these sellers: private persons, professionals, or the B-stock of partner shops. Omit for all.
- `include_deliverable` (boolean, optional): With a place: also the ads from anywhere whose seller can deliver.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `total` (integer | null, required): The number of ads the site counts; 0 on a page past the last one.
- `categories` (array, required): The categories the page offers, to pass back as category.
- `has_next_page` (boolean, required)
- `query` (string | null, optional)

## FAQ

### What does "Search Audiofanzine ads" do?

Search the classified ads of Audiofanzine (fr.audiofanzine.com, France), used music gear and shops' B-stock, with the site's own filters: words, category or brand, price range, kind of seller, kind of ad, place and distance, and its sort orders. Returns one page of up to 30 ads: id, link, title, price in euros and the price before the seller lowered it, price with the site's buyer protection, condition, delivery line, seller with their rating, city and country, distance, picture and date. Without ad_type, only ads that sell are returned; a wanted ad often shows no price. With a postcode or a country, the ads are those near that place, plus those that can be delivered unless include_deliverable is false. The site shows no delivery price. categories gives the ids to pass back as category. A search with no match, or a page past the last one, returns an empty list.

### How do I automatically search Audiofanzine ads on audiofanzine.com?

Ask an AI agent connected to Reduck to run reduck/audiofanzine.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/search-products

### Is there a audiofanzine.com API to search Audiofanzine ads?

You do not need one. "Search Audiofanzine ads" drives the real audiofanzine.com pages in a browser, so it works whether or not audiofanzine.com offers an API for this.

### What information do I need to provide?

Optional: page, sort, limit, query, radius, ad_type, country, zipCode, category, maxPrice, minPrice, seller_type, include_deliverable.

### What does it return?

It returns url, page, items, query, total, categories, has_next_page.

### Do I need to be logged in to audiofanzine.com?

No. It only uses pages of audiofanzine.com that are reachable without signing in.

### Does it change anything on audiofanzine.com, or only read data?

It only reads. It looks things up on audiofanzine.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audiofanzine.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audiofanzine.com/search-products
