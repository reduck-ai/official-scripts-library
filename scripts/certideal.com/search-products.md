# Search CertiDeal products

Automatically search CertiDeal products on certideal.com. Search CertiDeal France (certideal.com), a shop of refurbished phones, laptops, tablets and accessories. As the site's own search does, a query that names a model (iPhone 13) gives the products of that model, with their price in euros, the price before a discount, the price when new, the condition grade, the shipping time, the promo codes that apply with their conditions, and a picture; a more precise query (iPhone 13 256 Go) gives the matching products of the whole shop. categories lists the other models that match: pass the id of one as category to read it. The products of a model can be sorted by price, and narrowed to a price range or to the values that filters lists (storage, condition, colour, shipping time); a search that opens no model refuses these. Returns the total and one page at a time. A search with no match returns items empty. The site rates the shop, not its products, so rating is null.

- Site: certideal.com
- Address: `reduck/certideal.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/certideal.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/certideal.com/search-products
```

## Input

- `query` (string, required): Words to search, for example "iphone 13" or "macbook air 2020".
- `page` (integer, optional)
- `sort` (string, optional): The two sorts of the site, for the products of a model. price_asc is the site's own order.
- `limit` (integer, optional)
- `filters` (array, optional): Filter values by their id, from filters of an earlier call for the same model (for example 114_7 for 128 Go).
- `category` (string, optional): The id of a model or category, from categories of an earlier call. Omit to read the first one that matches the query.
- `price_max` (number, optional): In euros, for the products of a model.
- `price_min` (number, optional): In euros, for the products of a model.

## Output

- `url` (string, required): The page of the model that was read, or the shop's home page, where the search shows its results.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of results over all pages, as the site counts them.
- `filters` (array, required): The filters of the model that was read, with the number of products of each value. Empty for a search of the whole shop.
- `category` (object | null, required): The model whose products are in items. Null when items are the results of the whole shop.
- `currency` (string, required)
- `categories` (array, required): The models and categories the search shows, in its order.
- `promotions` (array, required): Every promo code the shop announces now, also those that apply to no product of this page.
- `has_next_page` (boolean, required)
- `query_searched` (string, required): The words the site searched: it drops the last ones when all of them together match nothing.

## FAQ

### What does "Search CertiDeal products" do?

Search CertiDeal France (certideal.com), a shop of refurbished phones, laptops, tablets and accessories. As the site's own search does, a query that names a model (iPhone 13) gives the products of that model, with their price in euros, the price before a discount, the price when new, the condition grade, the shipping time, the promo codes that apply with their conditions, and a picture; a more precise query (iPhone 13 256 Go) gives the matching products of the whole shop. categories lists the other models that match: pass the id of one as category to read it. The products of a model can be sorted by price, and narrowed to a price range or to the values that filters lists (storage, condition, colour, shipping time); a search that opens no model refuses these. Returns the total and one page at a time. A search with no match returns items empty. The site rates the shop, not its products, so rating is null.

### How do I automatically search CertiDeal products on certideal.com?

Ask an AI agent connected to Reduck to run reduck/certideal.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/certideal.com/search-products

### Is there a certideal.com API to search CertiDeal products?

You do not need one. "Search CertiDeal products" drives the real certideal.com pages in a browser, so it works whether or not certideal.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, category, price_max, price_min.

### What does it return?

It returns url, page, items, query, total, filters, category, currency, categories, promotions, has_next_page, query_searched.

### Do I need to be logged in to certideal.com?

No. It only uses pages of certideal.com that are reachable without signing in.

### Does it change anything on certideal.com, or only read data?

It only reads. It looks things up on certideal.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/certideal.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/certideal.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/certideal.com/search-products
