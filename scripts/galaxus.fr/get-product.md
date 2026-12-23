# Get Galaxus France product

Automatically get Galaxus France product on galaxus.fr. Fetch one Galaxus France (galaxus.fr) product page by product number or link. Returns name, brand, category path, barcode and manufacturer number, price and struck-through price in euros, discount, badges, rating and review count, every picture, the featured offer's seller (Galaxus or a marketplace seller, with its country), the delivery date or window and stock as the page writes them and as dates and a quantity, the postcode the estimate is for, the shipping line, description, key points, every specification, the versions of the product (color, size) with their product numbers, return policy, warranty, important remarks, price history summary and test report grade. It also returns every offer of the page's list of offers, new and used, with seller, seller country, price, availability and link. The text of the reviews is not in the result. Delivery estimates are for a postcode Galaxus estimates when no delivery place is set. Texts are in French. An unknown product number fails with an error that says so.

- Site: galaxus.fr
- Address: `reduck/galaxus.fr/get-product`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/get-product
```

## Input

- `product` (string, required): Galaxus France product number (product_id of Search Galaxus France products) or product link. A link with an offer selected (offertype, offerid) opens that offer.

## Output

- `url` (string, required): The product page.
- `name` (string | null, required): The name as the page writes it, brand first when the site shows it.
- `price` (number | null, required): Price in euros, VAT included. Null when the page shows no price.
- `images` (array, required): Every picture of the product page, main one first.
- `offers` (array, required): Every offer of the page's list of offers, new ones then used ones, in the site's order. Empty when the page lists no other offer than the featured one.
- `seller` (string | null, required): Seller of the featured offer: Galaxus, or the name of the marketplace seller.
- `currency` (string | null, required): EUR. Null when price is null.
- `requested` (string, required): The product argument as given.
- `product_id` (string, required): Galaxus product number.
- `ean` (string | null, optional): Barcode number (GTIN).
- `brand` (string | null, optional)
- `labels` (array, optional): Badges as the site codes them, for example DISCOUNT or USED_AND_CHECKED.
- `rating` (number | null, optional): Average customer rating out of 5. Null when nobody rated the product.
- `summary` (array, optional): The page's key points.
- `category` (string | null, optional): The product type, in French.
- `delivery` (string | null, optional): The delivery line of the page, in French. Null when the page shows none.
- `offer_id` (string | null, optional): The id of the featured offer.
- `variants` (array, optional): The versions of the product the page offers (color, size), this one included, each a product of its own. Empty when there are none.
- `condition` (string | null, optional): The condition of a used item, in the page's words. Null for a new item.
- `incentive` (string | null, optional): A short promotional text, when there is one.
- `breadcrumb` (array, optional): Category path, in French.
- `list_price` (number | null, optional): The struck-through comparison price in euros. Null when the page shows none.
- `offer_type` (string | null, optional): The kind of the featured offer: RETAIL (sold and shipped by Galaxus), MARKETPLACE or REFURBISHED (a used and checked item).
- `properties` (string | null, optional): Short attributes the site adds to the name, for example the size.
- `seller_url` (string | null, optional): The marketplace seller's page on Galaxus.
- `stock_text` (string | null, optional): The stock line of the page, in French.
- `delivery_to` (string | null, optional): Last day of the delivery window, ISO 8601 in UTC.
- `description` (string | null, optional): Product description as plain text, in French.
- `launches_at` (string | null, optional): Release date of a product not yet on sale.
- `availability` (string | null, optional): The stock line of the page in its words, else its delivery line. Null when the page shows neither.
- `review_count` (integer, optional)
- `delivery_date` (string | null, optional): The delivery date the page shows when it gives one day, ISO 8601 in UTC (midnight in France).
- `delivery_from` (string | null, optional): First day of the delivery window, ISO 8601 in UTC. Same as delivery_date when the page gives one day.
- `delivery_text` (string | null, optional): The same line as delivery.
- `price_history` (object | null, optional): The summary of the page's price chart.
- `return_policy` (string | null, optional)
- `shipping_text` (string | null, optional): The shipping line under the cart button, in French.
- `price_excl_vat` (number | null, optional)
- `seller_country` (string | null, optional): Country of the marketplace seller, as a code. Null for Galaxus.
- `shipping_price` (number | null, optional): What delivery adds to price, in euros: 0 when the page says that shipping is free. Null when the page sets a condition or shows no shipping line.
- `specifications` (array, optional): Every specification of the page, in French, with its group.
- `stock_location` (string | null, optional): Where the stock is, as the site codes it, for example OnCentralWarehouseStock or OnThirdPartySupplierStock.
- `stock_quantity` (integer | null, optional): Units in stock as the site counts them.
- `can_add_to_cart` (boolean | null, optional)
- `list_price_type` (string | null, optional): What the struck-through price is, as the site codes it, for example SALES_PRICE_BEFORE or NEW (the price new, for a used item).
- `warranty_months` (integer | null, optional): Statutory warranty in months.
- `minimum_quantity` (integer | null, optional)
- `availability_icon` (string | null, optional): The availability icon as the site codes it, for example TICK or FULL.
- `delivery_zip_code` (string | null, optional): The postcode the delivery estimate is for. Without a delivery place set, Galaxus estimates one.
- `important_remarks` (array, optional)
- `test_report_count` (integer, optional): Number of external test reports.
- `test_report_grade` (string | null, optional): Average grade of the test reports, in French.
- `key_specifications` (array, optional)
- `discount_percentage` (number | null, optional)
- `manufacturer_number` (string | null, optional)

## FAQ

### What does "Get Galaxus France product" do?

Fetch one Galaxus France (galaxus.fr) product page by product number or link. Returns name, brand, category path, barcode and manufacturer number, price and struck-through price in euros, discount, badges, rating and review count, every picture, the featured offer's seller (Galaxus or a marketplace seller, with its country), the delivery date or window and stock as the page writes them and as dates and a quantity, the postcode the estimate is for, the shipping line, description, key points, every specification, the versions of the product (color, size) with their product numbers, return policy, warranty, important remarks, price history summary and test report grade. It also returns every offer of the page's list of offers, new and used, with seller, seller country, price, availability and link. The text of the reviews is not in the result. Delivery estimates are for a postcode Galaxus estimates when no delivery place is set. Texts are in French. An unknown product number fails with an error that says so.

### How do I automatically get Galaxus France product on galaxus.fr?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/get-product

### Is there a galaxus.fr API to get Galaxus France product?

You do not need one. "Get Galaxus France product" drives the real galaxus.fr pages in a browser, so it works whether or not galaxus.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, images, labels, offers, rating, seller, summary, category, currency, delivery, offer_id, variants, condition, incentive, requested, breadcrumb, list_price, offer_type, product_id, properties, seller_url, stock_text, delivery_to, description, launches_at, availability, review_count, delivery_date, delivery_from, delivery_text, price_history, return_policy, shipping_text, price_excl_vat, seller_country, shipping_price, specifications, stock_location, stock_quantity, can_add_to_cart, list_price_type, warranty_months, minimum_quantity, availability_icon, delivery_zip_code, important_remarks, test_report_count, test_report_grade, key_specifications, discount_percentage, manufacturer_number.

### Do I need to be logged in to galaxus.fr?

No. It only uses pages of galaxus.fr that are reachable without signing in.

### Does it change anything on galaxus.fr, or only read data?

It only reads. It looks things up on galaxus.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.fr/get-product
