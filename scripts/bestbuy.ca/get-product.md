# Get Best Buy Canada product

Automatically get Best Buy Canada product on bestbuy.ca. Fetch one Best Buy Canada (bestbuy.ca) product by its SKU or its page URL, in English or French: name, link, all images, brand, model, UPC, category, descriptions, price, regular price and sale end date (CAD), environmental handling fee (included in the price in Quebec and New Brunswick, as on the site), the special offers the page lists (savings with the purchase of other items, financing credits) and its Best Buy Membership line when it shows one, condition, seller (Best Buy or the Marketplace seller), availability, store pickup and delivery in Best Buy's words, whether a Marketplace seller ships free, specifications, what is in the box, warranties offered, rating, review count, star breakdown and the first page of reviews (up to 10, most relevant first). zipCode sets the Canadian postal code to deliver to, and ships_to names the one used (Toronto by default); Best Buy Canada delivers in Canada only. An unknown SKU, or a postal code that Best Buy does not know, fails with an error that says so.

- Site: bestbuy.ca
- Address: `reduck/bestbuy.ca/get-product`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestbuy.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/get-product
```

## Input

- `product` (string, required): The product's SKU (e.g. "19940872"), or its bestbuy.ca page URL as Search Best Buy Canada products returns it.
- `lang` (string, optional): Language of the site: en-CA (English) or fr-CA (French).
- `region` (string, optional): Canadian province code (ON, QC, BC, AB...) to shop from when zipCode is not given. Not used with zipCode, whose province applies.
- `zipCode` (string, optional): Canadian postal code to deliver to, e.g. "V6B 1A1": delivery, availability and price are for that place. Default: Best Buy's own postal code for region (M5G 2C3, Toronto, for ON).

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, in CAD, as the page shows it: in Quebec and New Brunswick it includes the environmental handling fee.
- `coupon` (string | null, required): What the shopper can do to pay less, in the page's words, one a line: each special offer the page lists ("Save $40 on Microsoft 365 Personal & Family with purchase of eligible laptops..."), and the Best Buy Membership line when the page shows it ("Sign in to unlock your exclusive offer on this product."). price never includes them. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5; null when no one rated it.
- `currency` (string, required)
- `delivery` (string | null, required): The page's delivery line for the place, in its words, e.g. "This will be delivered as early as tomorrow. Enjoy fast, free shipping on most orders over $35." or "Earliest delivery date for H2X 1Y4 is December 30, 2026." Null when the page gives no date and no free shipping, or when it could not be read.
- `ships_to` (string | null, required): The postal code that Best Buy uses for delivery, availability and price, as the page writes it, e.g. "M5G 2C3".
- `condition` (string | null, required): The Product Condition the page states, e.g. Brand New or Refurbished Excellent.
- `availability` (string | null, required): The page's stock line for the place, in its words, e.g. "Available to ship", "Available online only" or "Sold out online"; the pickup line when the product cannot ship but can be picked up, and the delivery line for an item delivered by appointment. Null when it could not be read.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says the Marketplace seller ships its orders free. Null otherwise: for its own products Best Buy only says that most orders over $35 ship free.
- `ehf` (number | null, optional): The environmental handling fee for the province, in CAD; 0 when none. Included in price in Quebec and New Brunswick, added to it elsewhere.
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `specs` (array, optional)
- `seller` (string | null, optional): The Marketplace seller's name, or Best Buy when Best Buy sells it.
- `reviews` (array, optional)
- `category` (string | null, optional)
- `list_price` (number | null, optional): The regular price when the product is on sale, with the same fee as price; null otherwise.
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
- `in_store_availability` (string | null, optional): The store pickup line for the place, e.g. "Available at nearby stores"; null when there is none.

## FAQ

### What does "Get Best Buy Canada product" do?

Fetch one Best Buy Canada (bestbuy.ca) product by its SKU or its page URL, in English or French: name, link, all images, brand, model, UPC, category, descriptions, price, regular price and sale end date (CAD), environmental handling fee (included in the price in Quebec and New Brunswick, as on the site), the special offers the page lists (savings with the purchase of other items, financing credits) and its Best Buy Membership line when it shows one, condition, seller (Best Buy or the Marketplace seller), availability, store pickup and delivery in Best Buy's words, whether a Marketplace seller ships free, specifications, what is in the box, warranties offered, rating, review count, star breakdown and the first page of reviews (up to 10, most relevant first). zipCode sets the Canadian postal code to deliver to, and ships_to names the one used (Toronto by default); Best Buy Canada delivers in Canada only. An unknown SKU, or a postal code that Best Buy does not know, fails with an error that says so.

### How do I automatically get Best Buy Canada product on bestbuy.ca?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/get-product

### Is there a bestbuy.ca API to get Best Buy Canada product?

You do not need one. "Get Best Buy Canada product" drives the real bestbuy.ca pages in a browser, so it works whether or not bestbuy.ca offers an API for this.

### What information do I need to provide?

Required: product. Optional: lang, region, zipCode.

### What does it return?

It returns ehf, sku, upc, url, name, brand, model, price, specs, coupon, images, rating, seller, reviews, category, currency, delivery, ships_to, condition, list_price, warranties, description, online_only, purchasable, availability, on_clearance, review_count, sale_ends_at, in_store_only, is_marketplace, shipping_price, rating_breakdown, whats_in_the_box, short_description, online_stock_count, in_store_availability.

### Do I need to be logged in to bestbuy.ca?

No. It only uses pages of bestbuy.ca that are reachable without signing in.

### Does it change anything on bestbuy.ca, or only read data?

It only reads. It looks things up on bestbuy.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestbuy.ca/get-product
