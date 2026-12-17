# Get Best Buy Canada product

Automatically get Best Buy Canada product on bestbuy.ca. Fetch one Best Buy Canada (bestbuy.ca) product by its SKU or its page URL, in English or French: name, link, all images, brand, model, UPC, category, descriptions, price, regular price and sale end date (CAD), environmental handling fee, condition, seller (Best Buy or the Marketplace seller), online and in-store availability, whether it ships free, specifications, what is in the box, warranties offered, rating, review count, star breakdown and the first page of reviews (up to 10, most relevant first). An unknown SKU fails with an error that says so. When Best Buy refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: bestbuy.ca
- Address: `reduck/bestbuy.ca/get-product`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestbuy.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/get-product
```

## Input

- `product` (string, required): The product's SKU (e.g. "19940872"), or its bestbuy.ca page URL as Search Best Buy Canada products returns it.
- `lang` (string, optional): Language of the site: en-CA (English) or fr-CA (French).
- `region` (string, optional): Canadian province code that prices are shown for (ON, QC, BC, AB...). Best Buy's default is ON.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, in CAD.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5; null when no one rated it.
- `currency` (string, required)
- `delivery` (string | null, required): Null: the delivery line depends on a postal code the script does not set.
- `condition` (string | null, required): The Product Condition the page states, e.g. Brand New or Refurbished Excellent.
- `availability` (string | null, required): Best Buy's online availability for the product, in its own words or code (e.g. InStock, SoldOutOnline, Preorder).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when Best Buy marks the product as shipping free; null otherwise, as the price depends on the address.
- `ehf` (number | null, optional): The fee Best Buy adds to price, in CAD; 0 when none.
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `specs` (array, optional)
- `seller` (string | null, optional): The Marketplace seller's name, or Best Buy when Best Buy sells it.
- `reviews` (array, optional)
- `category` (string | null, optional)
- `list_price` (number | null, optional): The regular price when the product is on sale; null otherwise.
- `warranties` (array, optional)
- `description` (string | null, optional): The long description, as text.
- `online_only` (boolean, optional)
- `purchasable` (boolean | null, optional)
- `on_clearance` (boolean, optional)
- `sale_ends_at` (string | null, optional): When the sale price ends, as Best Buy gives it.
- `in_store_only` (boolean, optional)
- `is_marketplace` (boolean, optional)
- `rating_breakdown` (object | null, optional)
- `whats_in_the_box` (array, optional)
- `short_description` (string | null, optional)
- `online_stock_count` (integer | null, optional)
- `in_store_availability` (string | null, optional)

## FAQ

### What does "Get Best Buy Canada product" do?

Fetch one Best Buy Canada (bestbuy.ca) product by its SKU or its page URL, in English or French: name, link, all images, brand, model, UPC, category, descriptions, price, regular price and sale end date (CAD), environmental handling fee, condition, seller (Best Buy or the Marketplace seller), online and in-store availability, whether it ships free, specifications, what is in the box, warranties offered, rating, review count, star breakdown and the first page of reviews (up to 10, most relevant first). An unknown SKU fails with an error that says so. When Best Buy refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Best Buy Canada product on bestbuy.ca?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/get-product

### Is there a bestbuy.ca API to get Best Buy Canada product?

You do not need one. "Get Best Buy Canada product" drives the real bestbuy.ca pages in a browser, so it works whether or not bestbuy.ca offers an API for this.

### What information do I need to provide?

Required: product. Optional: lang, region.

### What does it return?

It returns ehf, sku, upc, url, name, brand, model, price, specs, images, rating, seller, reviews, category, currency, delivery, condition, list_price, warranties, description, online_only, purchasable, availability, on_clearance, review_count, sale_ends_at, in_store_only, is_marketplace, shipping_price, rating_breakdown, whats_in_the_box, short_description, online_stock_count, in_store_availability.

### Do I need to be logged in to bestbuy.ca?

No. It only uses pages of bestbuy.ca that are reachable without signing in.

### Does it change anything on bestbuy.ca, or only read data?

It only reads. It looks things up on bestbuy.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestbuy.ca/get-product
