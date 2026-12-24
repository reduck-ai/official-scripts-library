# Search Kijiji ads

Automatically search Kijiji ads on kijiji.ca. Search Kijiji.ca classified ads by keywords, with Kijiji's own filters: category and location (by their Kijiji ids, 0 for all of Canada) or a Canadian postal code (the ads within 50 km of it, as Kijiji's location picker sets it), sort order, price range, price type (free or contact) and offering or wanted ads. Returns one page of 40 ads plus the sponsored ads Kijiji shows above them: each ad's id, link, title, price in Canadian dollars (null when the ad asks to be contacted, is free or is a swap), its earlier price when the seller lowered it, price type, pictures, description excerpt, place, address, posting date, whether it is sponsored and whether its seller is verified, and the place the search is set to. Also returns the total count and whether a next page exists. A search with no match returns an empty list.

- Site: kijiji.ca
- Address: `reduck/kijiji.ca/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kijiji.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kijiji.ca/search-products
```

## Input

- `page` (integer, optional)
- `sort` (string, optional)
- `query` (string, optional): Words to search for. Empty lists every ad of the category and location.
- `ad_type` (string, optional)
- `zipCode` (string, optional): A Canadian postal code ("M5V 2T6"): the search covers the ads within 50 km of it, as Kijiji's location picker sets it. Leave location_id at 0 with it.
- `max_price` (number, optional)
- `min_price` (number, optional)
- `price_type` (string, optional): Only free ads, or only ads that ask to be contacted for the price.
- `category_id` (integer, optional): Kijiji category id: 0 all categories, 10 Buy & Sell, 27 Cars & Vehicles, 34 Real Estate, 45 Jobs, 72 Services, 112 Pets, 1 Community; sub-categories have their own ids (773 Laptops).
- `location_id` (integer, optional): Kijiji location id: 0 Canada, 9001 Québec, 9002 Nova Scotia, 9003 Alberta, 9004 Ontario, 9005 New Brunswick, 9006 Manitoba, 9007 British Columbia, 9008 Newfoundland, 9009 Saskatchewan, 9010 Territories, 9011 Prince Edward Island; cities have their own ids (1700185 Ottawa).

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `sort` (string | null, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Kijiji ads" do?

Search Kijiji.ca classified ads by keywords, with Kijiji's own filters: category and location (by their Kijiji ids, 0 for all of Canada) or a Canadian postal code (the ads within 50 km of it, as Kijiji's location picker sets it), sort order, price range, price type (free or contact) and offering or wanted ads. Returns one page of 40 ads plus the sponsored ads Kijiji shows above them: each ad's id, link, title, price in Canadian dollars (null when the ad asks to be contacted, is free or is a swap), its earlier price when the seller lowered it, price type, pictures, description excerpt, place, address, posting date, whether it is sponsored and whether its seller is verified, and the place the search is set to. Also returns the total count and whether a next page exists. A search with no match returns an empty list.

### How do I automatically search Kijiji ads on kijiji.ca?

Ask an AI agent connected to Reduck to run reduck/kijiji.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kijiji.ca/search-products

### Is there a kijiji.ca API to search Kijiji ads?

You do not need one. "Search Kijiji ads" drives the real kijiji.ca pages in a browser, so it works whether or not kijiji.ca offers an API for this.

### What information do I need to provide?

Optional: page, sort, query, ad_type, zipCode, max_price, min_price, price_type, category_id, location_id.

### What does it return?

It returns url, page, sort, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to kijiji.ca?

No. It only uses pages of kijiji.ca that are reachable without signing in.

### Does it change anything on kijiji.ca, or only read data?

It only reads. It looks things up on kijiji.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kijiji.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kijiji.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kijiji.ca/search-products
