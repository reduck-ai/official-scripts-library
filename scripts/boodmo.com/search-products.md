# Search boodmo car parts

Automatically search boodmo car parts on boodmo.com. Search car spare parts on boodmo.com, the Indian marketplace, by free text (Bosch oil filter Maruti Swift) or by part number (04E115561). For words, boodmo asks which category of part is meant: this reads the parts of the category it ranks first, kept to the car maker, the model and the part brand it recognised in the query, and returns that choice in category, understood and categories. Pass another category_id of categories to read that one. For a part number, it reads the matching parts; boodmo limits these searches to a number per day for one address, and then refuses the run. Returns one page (48 parts of a category, 25 of a part number) with each part's id, url, name, brand, masked part number, price in rupees, struck-through MRP, picture, badges, free delivery and seller. Sort by price (boodmo's own order, which is not strict), or filter by brand, origin, price range, free delivery and parts fulfilled by boodmo. A query that names a car but no part fails with an error that says to name the part. An empty list means boodmo has no match. Results name no delivery place: get-product takes a pincode. boodmo shows no customer reviews of parts, so rating and review_count are null.

- Site: boodmo.com
- Address: `reduck/boodmo.com/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boodmo.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boodmo.com/search-products
```

## Input

- `query` (string, required): Words that name the part, with the car or the part brand when wanted, or a part number.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): The order of the parts.
- `limit` (integer, optional): Return at most this many parts of the page.
- `origin` (string, optional): Only parts of this origin.
- `brand_id` (integer, optional): Only this part brand, by its id in brands. It replaces the brand recognised in the query.
- `price_max` (integer, optional): Highest price, in rupees.
- `price_min` (integer, optional): Lowest price, in rupees.
- `category_id` (integer, optional): Read this category of categories, not the one boodmo ranks first.
- `free_delivery` (boolean, optional): Only parts with free delivery.
- `fulfilled_by_boodmo` (boolean, optional): Only parts that boodmo stores and packs.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `brands` (array, optional): The part brands on this page, with the id brand_id takes.
- `category` (object | null, optional): The category read. Null for a part number.
- `categories` (array, optional): The categories boodmo offers for these words, the best first.
- `understood` (object | null, optional): What boodmo recognised in the query. A year is not applied: boodmo then asks for the exact version of the car.

## FAQ

### What does "Search boodmo car parts" do?

Search car spare parts on boodmo.com, the Indian marketplace, by free text (Bosch oil filter Maruti Swift) or by part number (04E115561). For words, boodmo asks which category of part is meant: this reads the parts of the category it ranks first, kept to the car maker, the model and the part brand it recognised in the query, and returns that choice in category, understood and categories. Pass another category_id of categories to read that one. For a part number, it reads the matching parts; boodmo limits these searches to a number per day for one address, and then refuses the run. Returns one page (48 parts of a category, 25 of a part number) with each part's id, url, name, brand, masked part number, price in rupees, struck-through MRP, picture, badges, free delivery and seller. Sort by price (boodmo's own order, which is not strict), or filter by brand, origin, price range, free delivery and parts fulfilled by boodmo. A query that names a car but no part fails with an error that says to name the part. An empty list means boodmo has no match. Results name no delivery place: get-product takes a pincode. boodmo shows no customer reviews of parts, so rating and review_count are null.

### How do I automatically search boodmo car parts on boodmo.com?

Ask an AI agent connected to Reduck to run reduck/boodmo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boodmo.com/search-products

### Is there a boodmo.com API to search boodmo car parts?

You do not need one. "Search boodmo car parts" drives the real boodmo.com pages in a browser, so it works whether or not boodmo.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, origin, brand_id, price_max, price_min, category_id, free_delivery, fulfilled_by_boodmo.

### What does it return?

It returns url, page, items, query, brands, category, currency, categories, understood, has_next_page, total_results.

### Do I need to be logged in to boodmo.com?

No. It only uses pages of boodmo.com that are reachable without signing in.

### Does it change anything on boodmo.com, or only read data?

It only reads. It looks things up on boodmo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boodmo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boodmo.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boodmo.com/search-products
