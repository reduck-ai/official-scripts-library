# Get Galaxus Switzerland product

Automatically get Galaxus Switzerland product on galaxus.ch. Fetch one Galaxus Switzerland (galaxus.ch) product page by product number or link, in any language of the site (a Google Shopping link to galaxus.ch works). Returns name, brand, category path, barcode and manufacturer number, price and struck-through price in Swiss francs (CHF), discount, badges, rating and review count, every picture, the featured offer's seller (Galaxus or a marketplace seller, with its country), availability (the stock line, else the delivery line), the delivery line and stock line as the page writes them and the delivery window as dates, the shipping line and shipping price (0 when shipping is free, null when it depends on the order total), the condition of a used item a person sells, description, key points, every specification, the versions of the product (colour, size) with their product numbers, return policy, warranty, important notes, price history summary and test report grade. It also returns every offer of the page's list of offers, new and used: Galaxus's own offer and each marketplace offer, with seller, seller country, price, availability and link. Texts are in English. An unknown product number fails with an error that says so.

- Site: galaxus.ch
- Address: `reduck/galaxus.ch/get-product`
- Updated: 2026-12-24 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.ch/get-product
```

## Input

- `product` (string, required): Galaxus Switzerland product number (product_id of Search Galaxus Switzerland products, for example 76484646) or galaxus.ch product link, in any language of the site (for example https://www.galaxus.ch/en/s1/product/soundcore-liberty-buds-anc-wireless-headphones-76484646). A link with an offer selected (offertype, offerid) opens that offer.

## Output

- `url` (string, required): The product page, in English, with the offer selected when the link chose one.
- `name` (string | null, required): The name as the page writes it, brand first when the site shows it.
- `price` (number | null, required): Price in Swiss francs, VAT included. Null when the page shows no price.
- `images` (array, required): Every picture of the product page, main one first.
- `offers` (array, required): Every offer of the page's list of offers, new ones then used ones, in the site's order: Galaxus's own offer and each marketplace offer. Empty when the page lists no other offer than the featured one.
- `rating` (number | null, required): Average customer rating out of 5. Null when nobody rated the product.
- `seller` (string | null, required): Seller of the featured offer: Galaxus, or the name of the marketplace seller.
- `currency` (string | null, required): The currency of price, as a code: CHF. Null when price is null.
- `delivery` (string | null, required): The delivery line of the page, in its words, for example "Delivered between Wed, 23.12. and Thu, 31.12.", or "Contact by shipping company, Earliest delivery on Wed, 30.12." for a bulky item. Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for its delivery line. Null when it names none, as the Swiss shop does: its delivery line is one promise for its whole area, Switzerland and Liechtenstein.
- `condition` (string | null, required): The condition of a used item a person sells, in the seller's words, for example "As good as new". Null for a new item.
- `requested` (string, required): The product argument as given.
- `product_id` (string, required): Galaxus product number.
- `availability` (string | null, required): The stock line of the page in its words ("6 pieces in stock at supplier"), else its delivery line. Null when the page shows neither.
- `review_count` (integer, required)
- `shipping_price` (number | null, required): What delivery adds to price, in Swiss francs: 0 when the page says shipping is free. Null when the page shows a condition ("Free shipping on orders over 50.–") or no shipping line.
- `ean` (string | null, optional): Barcode number (GTIN).
- `brand` (string | null, optional)
- `labels` (array, optional): Badges as the site codes them, for example DISCOUNT, USED or USED_AND_CHECKED.
- `summary` (array, optional): The page's "At a glance" points.
- `category` (string | null, optional): The product type, in English.
- `offer_id` (string | null, optional): The id of the featured offer.
- `variants` (array, optional): The versions of the product the page offers (color, size), this one included, each a product of its own. Empty when there are none.
- `incentive` (string | null, optional): A short promotional text the card shows, when there is one.
- `breadcrumb` (array, optional): Category path, in English.
- `list_price` (number | null, optional): The struck-through comparison price in Swiss francs. Null when the page shows none.
- `offer_type` (string | null, optional): The kind of the featured offer (the price and seller the page shows first), as the site codes it: RETAIL (sold and shipped by Galaxus), MARKETPLACE (a marketplace seller), REFURBISHED (a used and checked item) or RESALE (a used item a person sells).
- `properties` (string | null, optional): Short attributes the site adds to the name, for example the platform or the size.
- `seller_url` (string | null, optional): The marketplace seller's page on Galaxus.
- `stock_text` (string | null, optional): The stock line of the page, in English, for example "6 pieces in stock at supplier" or "Only 2 pieces in stock at third-party supplier".
- `delivery_to` (string | null, optional): Last day of the delivery window, ISO 8601 in UTC (midnight in Switzerland).
- `description` (string | null, optional): Product description as plain text, in English.
- `launches_at` (string | null, optional): Release date of a product not yet on sale.
- `sale_ends_at` (string | null, optional): When the sale of a used item a person sells ends, ISO 8601. Null for other offers.
- `delivery_date` (string | null, optional): The delivery date the page shows when it gives one day, ISO 8601 in UTC (midnight in Switzerland, so 23:00 Z of the day before).
- `delivery_from` (string | null, optional): First day of the delivery window, ISO 8601 in UTC (midnight in Switzerland). Same as delivery_date when the page gives one day; the earliest day for an item a shipping company brings.
- `price_history` (object | null, optional): The summary of the page's price chart.
- `return_policy` (string | null, optional)
- `shipping_text` (string | null, optional): The shipping line under the cart button, in English, for example "Free shipping" or "Free shipping on orders over 50.–".
- `price_excl_vat` (number | null, optional)
- `seller_country` (string | null, optional): Country of the marketplace seller, as a code (CH, DE). Null for Galaxus.
- `specifications` (array, optional): Every specification of the page, in English, with its group.
- `stock_location` (string | null, optional): Where the stock is, as the site codes it, for example OnCentralWarehouseStock (Galaxus warehouse) or OnThirdPartySupplierStock (the supplier).
- `stock_quantity` (integer | null, optional): Units in stock as the site counts them.
- `can_add_to_cart` (boolean | null, optional)
- `list_price_type` (string | null, optional): What the struck-through price is, as the site codes it, for example SALES_PRICE_BEFORE (the price before the sale) or NEW (the price new, for a used item).
- `warranty_months` (integer | null, optional): Statutory warranty in months.
- `minimum_quantity` (integer | null, optional)
- `availability_icon` (string | null, optional): The availability icon as the site codes it, for example TICK (green tick), FULL (full green dot), THREE_QUARTER, HALF, QUARTER.
- `delivery_zip_code` (string | null, optional): The Swiss postcode the delivery estimate is for, when the page names one. Null when Galaxus estimates without a delivery place.
- `important_remarks` (array, optional): The page's "Important notes", for example a limit of one unit per customer.
- `test_report_count` (integer, optional): Number of external test reports.
- `test_report_grade` (string | null, optional): Average grade of the test reports, in English, for example Good.
- `key_specifications` (array, optional)
- `discount_percentage` (number | null, optional): The discount the site shows next to the struck-through price.
- `manufacturer_number` (string | null, optional)

## FAQ

### What does "Get Galaxus Switzerland product" do?

Fetch one Galaxus Switzerland (galaxus.ch) product page by product number or link, in any language of the site (a Google Shopping link to galaxus.ch works). Returns name, brand, category path, barcode and manufacturer number, price and struck-through price in Swiss francs (CHF), discount, badges, rating and review count, every picture, the featured offer's seller (Galaxus or a marketplace seller, with its country), availability (the stock line, else the delivery line), the delivery line and stock line as the page writes them and the delivery window as dates, the shipping line and shipping price (0 when shipping is free, null when it depends on the order total), the condition of a used item a person sells, description, key points, every specification, the versions of the product (colour, size) with their product numbers, return policy, warranty, important notes, price history summary and test report grade. It also returns every offer of the page's list of offers, new and used: Galaxus's own offer and each marketplace offer, with seller, seller country, price, availability and link. Texts are in English. An unknown product number fails with an error that says so.

### How do I automatically get Galaxus Switzerland product on galaxus.ch?

Ask an AI agent connected to Reduck to run reduck/galaxus.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.ch/get-product

### Is there a galaxus.ch API to get Galaxus Switzerland product?

You do not need one. "Get Galaxus Switzerland product" drives the real galaxus.ch pages in a browser, so it works whether or not galaxus.ch offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, images, labels, offers, rating, seller, summary, category, currency, delivery, offer_id, ships_to, variants, condition, incentive, requested, breadcrumb, list_price, offer_type, product_id, properties, seller_url, stock_text, delivery_to, description, launches_at, availability, review_count, sale_ends_at, delivery_date, delivery_from, price_history, return_policy, shipping_text, price_excl_vat, seller_country, shipping_price, specifications, stock_location, stock_quantity, can_add_to_cart, list_price_type, warranty_months, minimum_quantity, availability_icon, delivery_zip_code, important_remarks, test_report_count, test_report_grade, key_specifications, discount_percentage, manufacturer_number.

### Do I need to be logged in to galaxus.ch?

No. It only uses pages of galaxus.ch that are reachable without signing in.

### Does it change anything on galaxus.ch, or only read data?

It only reads. It looks things up on galaxus.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.ch/get-product
