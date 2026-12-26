# Get digitec.ch product

Automatically get digitec.ch product on digitec.ch. Read one digitec.ch product page from its URL or its id: name, brand, properties, barcode, description, price in CHF, the struck price (before a sale, or last price new for a used item) with its rebate, promotion stock, volume price, offer type and seller, the condition and details of a used offer, the delivery and stock lines and the shipping line as the page writes them, the shipping price (0 when shipping is free, null when it is free only from a minimum order), rating, review count, category and all pictures. digitec delivers under one promise for its whole area, with no postcode or country to choose, so ships_to is null. A product digitec no longer has returns with no price and the page's own line as availability. The id and URL returned are those of the page the browser ends on, which is on galaxus.ch for a product only that sister shop sells. An unknown product number fails with an error that says so. Reviews themselves are not returned.

- Site: digitec.ch
- Address: `reduck/digitec.ch/get-product`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/digitec.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/digitec.ch/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it. Used when url is not given.
- `url` (string, optional): The product page URL, as search-products returns it (it can carry an offer of a used item).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The place the page names for its delivery line. Null: digitec names none, its delivery line is one promise for its whole delivery area.
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line, else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says shipping is free. Null when it is free only from a minimum order (see shipping), or when the page shows no shipping line.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `labels` (array, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `shipping` (string | null, optional)
- `list_price` (number | null, optional)
- `offer_type` (string | null, optional)
- `properties` (string | null, optional)
- `description` (string | null, optional)
- `volume_price` (number | null, optional)
- `rebate_percent` (number | null, optional)
- `resale_details` (array, optional)
- `list_price_kind` (string | null, optional): SALES_PRICE_BEFORE ("statt") or LAST_NEW ("zuletzt neu").
- `promotion_items` (integer | null, optional)
- `availability_class` (string | null, optional)
- `volume_min_quantity` (integer | null, optional)
- `promotion_items_sold` (integer | null, optional)

## FAQ

### What does "Get digitec.ch product" do?

Read one digitec.ch product page from its URL or its id: name, brand, properties, barcode, description, price in CHF, the struck price (before a sale, or last price new for a used item) with its rebate, promotion stock, volume price, offer type and seller, the condition and details of a used offer, the delivery and stock lines and the shipping line as the page writes them, the shipping price (0 when shipping is free, null when it is free only from a minimum order), rating, review count, category and all pictures. digitec delivers under one promise for its whole area, with no postcode or country to choose, so ships_to is null. A product digitec no longer has returns with no price and the page's own line as availability. The id and URL returned are those of the page the browser ends on, which is on galaxus.ch for a product only that sister shop sells. An unknown product number fails with an error that says so. Reviews themselves are not returned.

### How do I automatically get digitec.ch product on digitec.ch?

Ask an AI agent connected to Reduck to run reduck/digitec.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/digitec.ch/get-product

### Is there a digitec.ch API to get digitec.ch product?

You do not need one. "Get digitec.ch product" drives the real digitec.ch pages in a browser, so it works whether or not digitec.ch offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, brand, price, images, labels, rating, seller, category, currency, delivery, shipping, ships_to, condition, list_price, offer_type, properties, description, availability, review_count, volume_price, rebate_percent, resale_details, shipping_price, list_price_kind, promotion_items, availability_class, volume_min_quantity, promotion_items_sold.

### Do I need to be logged in to digitec.ch?

No. It only uses pages of digitec.ch that are reachable without signing in.

### Does it change anything on digitec.ch, or only read data?

It only reads. It looks things up on digitec.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/digitec.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/digitec.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/digitec.ch/get-product
