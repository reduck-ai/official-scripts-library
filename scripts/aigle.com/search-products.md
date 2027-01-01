# Search Aigle products

Automatically search Aigle products on aigle.com. Search aigle.com by keyword, model or product id, one results page of 40 at a time, with the shop's sort orders, price range and filters (gender, category, size, colour, discount, use, technology): each product colour's id, link, name, price, price before the discount, discount and other badges, pictures, benefits and other colours, with the total, the filters this search offers and whether more pages follow. Prices are for delivery in France unless country names another country of the shop's country picker: the prices, the discounts, the currency and the language are then those of that country's store. Some words open a category page of the shop (for example "soldes"): its products are returned, and listing_url gives the page. A search with no match returns an empty list; a page past the last one is refused. A card shows no stock, delivery or rating: Get Aigle product gives the delivery line and the sizes left. site_messages are the offers at the top of the site.

- Site: aigle.com
- Address: `reduck/aigle.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aigle.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aigle.com/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the shop's search box ("bottes de pluie"), a model ("aiglentine") or the start of a product id ("NB99").
- `page` (integer, optional): Results page, from 1. Each has 40 products.
- `sort` (string, optional): The shop's sort orders: bestsales (best sellers), newin (new products), prixdesc (highest price first), prixasc (lowest price first). Omit for the shop's own order. The shop sorts by the price before the discount.
- `limit` (integer, optional): How many products of the page to return, from its first one.
- `country` (string, optional): Country of delivery, as a code ("BE", "DE", "US"), among those of the shop's country picker. Default: France.
- `filters` (array, optional): Filters as id:value, taken from filters of an earlier call for the same query ("akeneo_gender:F", "akeneo_sizeShoesWeb:38"). Values of one filter are alternatives; different filters all apply.
- `max_price` (number, optional): Highest price, in the currency of the store. The shop compares it with the price before the discount.
- `min_price` (number, optional): Lowest price, in the currency of the store. The shop compares it with the price before the discount.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `title` (string | null, required)
- `total` (integer | null, required)
- `filters` (array, required)
- `currency` (string | null, required)
- `listing_url` (string, required): The page the shop answered with.
- `has_next_page` (boolean, required): True when a page follows this one.
- `site_messages` (array, required): The offers and delivery lines at the top of the site. They are for the whole basket.

## FAQ

### What does "Search Aigle products" do?

Search aigle.com by keyword, model or product id, one results page of 40 at a time, with the shop's sort orders, price range and filters (gender, category, size, colour, discount, use, technology): each product colour's id, link, name, price, price before the discount, discount and other badges, pictures, benefits and other colours, with the total, the filters this search offers and whether more pages follow. Prices are for delivery in France unless country names another country of the shop's country picker: the prices, the discounts, the currency and the language are then those of that country's store. Some words open a category page of the shop (for example "soldes"): its products are returned, and listing_url gives the page. A search with no match returns an empty list; a page past the last one is refused. A card shows no stock, delivery or rating: Get Aigle product gives the delivery line and the sizes left. site_messages are the offers at the top of the site.

### How do I automatically search Aigle products on aigle.com?

Ask an AI agent connected to Reduck to run reduck/aigle.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aigle.com/search-products

### Is there a aigle.com API to search Aigle products?

You do not need one. "Search Aigle products" drives the real aigle.com pages in a browser, so it works whether or not aigle.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, max_price, min_price.

### What does it return?

It returns page, items, query, title, total, filters, currency, listing_url, has_next_page, site_messages.

### Do I need to be logged in to aigle.com?

No. It only uses pages of aigle.com that are reachable without signing in.

### Does it change anything on aigle.com, or only read data?

It only reads. It looks things up on aigle.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aigle.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aigle.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aigle.com/search-products
