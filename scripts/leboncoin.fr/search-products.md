# Search Leboncoin products

Automatically search Leboncoin products on leboncoin.fr. Search the classified ads of leboncoin.fr with the filters of its search page: free text, category, city, price range, private or professional sellers, offers or demands, delivery only, urgent only, donations only, available only, the other filters of a category, and its sort (relevance, newest, oldest, price ascending or descending). Returns one page of up to 35 ads as items: id, link, title, price in euros and the price before the drop when the seller lowered it, buyer protection fee, condition, category, the labelled details of the ad, place, seller type and name, delivery, urgent and promoted flags, dates and photos, with the total, the page count and has_next_page. A search with no match returns an empty list; a page past the last one is refused with the page count. Promoted ads stay among the results whatever the sort.

- Site: leboncoin.fr
- Address: `reduck/leboncoin.fr/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leboncoin.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/search-products
```

## Input

- `page` (integer, optional): Result page, 35 ads a page. has_next_page says when to stop.
- `sort` (string, optional): Result order. Promoted ads stay among the results whatever the order.
- `limit` (integer, optional): Return at most this many ads of the page.
- `query` (string, optional): Free-text search, for example "iphone 13".
- `urgent` (boolean, optional): Only ads marked Urgent.
- `ad_type` (string, optional): offer (items for sale, the default) or demand (people looking for an item).
- `filters` (object, optional): Other filters of a category, as leboncoin writes them in the URL of a search with that filter: key to value, several values separated by commas, a range as min-max. For example {"phone_brand": "apple"} in category 17, or {"mileage": "0-50000"} in category 2.
- `category` (string, optional): A leboncoin category id, as category_id in the results (for example 17 for phones, 55 for bikes). Omit for every category.
- `donation` (boolean, optional): Only items given for free.
- `location` (string, optional): A city name, or several separated by commas, for example "Paris" or "Lyon,Marseille". Omit for the whole of France.
- `price_max` (integer, optional): Highest price in euros.
- `price_min` (integer, optional): Lowest price in euros.
- `shippable` (boolean, optional): Only ads with delivery, in the whole of France ("Étendre à la livraison").
- `owner_type` (string, optional): Only private sellers, or only professional sellers. Omit for both.
- `available_only` (boolean, optional): Only ads that are not reserved or sold ("Annonces disponibles uniquement").

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The ads of the page, in page order, promoted ones included.
- `query` (string | null, required)
- `total` (integer, required): The number of ads leboncoin reports for this search.
- `max_pages` (integer, required): The last page leboncoin serves for this search (at most 100).
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Leboncoin products" do?

Search the classified ads of leboncoin.fr with the filters of its search page: free text, category, city, price range, private or professional sellers, offers or demands, delivery only, urgent only, donations only, available only, the other filters of a category, and its sort (relevance, newest, oldest, price ascending or descending). Returns one page of up to 35 ads as items: id, link, title, price in euros and the price before the drop when the seller lowered it, buyer protection fee, condition, category, the labelled details of the ad, place, seller type and name, delivery, urgent and promoted flags, dates and photos, with the total, the page count and has_next_page. A search with no match returns an empty list; a page past the last one is refused with the page count. Promoted ads stay among the results whatever the sort.

### How do I automatically search Leboncoin products on leboncoin.fr?

Ask an AI agent connected to Reduck to run reduck/leboncoin.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/search-products

### Is there a leboncoin.fr API to search Leboncoin products?

You do not need one. "Search Leboncoin products" drives the real leboncoin.fr pages in a browser, so it works whether or not leboncoin.fr offers an API for this.

### What information do I need to provide?

Optional: page, sort, limit, query, urgent, ad_type, filters, category, donation, location, price_max, price_min, shippable, owner_type, available_only.

### What does it return?

It returns url, page, items, query, total, max_pages, has_next_page.

### Do I need to be logged in to leboncoin.fr?

No. It only uses pages of leboncoin.fr that are reachable without signing in.

### Does it change anything on leboncoin.fr, or only read data?

It only reads. It looks things up on leboncoin.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leboncoin.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leboncoin.fr/search-products
