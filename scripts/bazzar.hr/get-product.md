# Get Bazzar.hr product

Automatically get Bazzar.hr product on bazzar.hr. Read one product of the Croatian marketplace Bazzar.hr from its URL or its product code (Šifra proizvoda, e.g. DEG2XAV): name, brand, price in EUR without a coupon, with its label (some products show a second, higher price for payment in instalments: both are in prices, each with its label), coupon (the promo code with the lower price it brings and its condition, or a multi-buy offer), price before the discount, discount label, the lowest price of the last 30 days and the earlier price notes, availability (the stock line, e.g. "Dostupno odmah") and delivery (e.g. "Stiže za 1–3 radna dana", with the lowest cargo price of a bulky product), sizes or other variants with which are sold out, rating, review count, rating breakdown, the reviews the page shows, images, description, breadcrumb, EAN, and the seller who ships it. An out-of-stock product shows no price: price is null and availability says so. The page shows no exact delivery price, no condition and no delivery place: shipping_price, condition and ships_to are null. A code or URL of a product that does not exist fails with cause "not_found".

- Site: bazzar.hr
- Address: `reduck/bazzar.hr/get-product`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bazzar.hr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/get-product
```

## Input

- `id` (string, optional): The product code (Šifra proizvoda), e.g. DEG2XAV: the id of a search result. Give url or id.
- `url` (string, optional): The product's page on bazzar.hr, e.g. https://bazzar.hr/p/DEG2XAV-bosch-bbh3all28-... (the url of a search result).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay without the coupon: the one the page shows in large type, or its plain price when a coupon price takes the large type. Null when the product is out of stock: the page then shows none.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: the code to type with the price it gives and its condition (e.g. "Ostvari dodatni popust uz upisivanje promo kupona · 54,84 € SMART uz jednokratno plaćanje · Cijena s kuponom: 57,58 €"), or a multi-buy offer ("Akcija! 2 + 1 gratis!"). Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): When it arrives, and for a bulky product the lowest cargo price, in the page's words ("Stiže za 7–13 radnih dana · Cargo dostava od 31,80 €").
- `ships_to` (null, required): Null: the page names no place. Its delivery line is one promise for Croatia.
- `condition` (null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line of the page ("Dostupno odmah", "Trenutno nije na zalihi"), of the selected size when there are sizes.
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page shows no delivery price, or only the lowest one of a bulky product (in delivery), which depends on the zone.
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `prices` (array, optional): Every price the page shows without a coupon, in page order, each with its label.
- `seller` (string | null, optional): Who ships it (Šalje).
- `reviews` (array, optional): The reviews the page shows (its first page).
- `variants` (array, optional): The sizes or other options the page offers. Empty when it offers none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `seller_url` (string | null, optional)
- `description` (string | null, optional)
- `price_facts` (array, optional)
- `price_label` (string | null, optional): The label above that price, e.g. "Akcijska cijena uz popust za jednokratno plaćanje" (sale price with the one-time payment discount). Null when it has none.
- `price_notes` (array, optional)
- `discount_label` (string | null, optional)
- `shipping_notes` (array, optional)
- `variants_label` (string | null, optional)
- `list_price_text` (string | null, optional)
- `rating_breakdown` (array, optional)

## FAQ

### What does "Get Bazzar.hr product" do?

Read one product of the Croatian marketplace Bazzar.hr from its URL or its product code (Šifra proizvoda, e.g. DEG2XAV): name, brand, price in EUR without a coupon, with its label (some products show a second, higher price for payment in instalments: both are in prices, each with its label), coupon (the promo code with the lower price it brings and its condition, or a multi-buy offer), price before the discount, discount label, the lowest price of the last 30 days and the earlier price notes, availability (the stock line, e.g. "Dostupno odmah") and delivery (e.g. "Stiže za 1–3 radna dana", with the lowest cargo price of a bulky product), sizes or other variants with which are sold out, rating, review count, rating breakdown, the reviews the page shows, images, description, breadcrumb, EAN, and the seller who ships it. An out-of-stock product shows no price: price is null and availability says so. The page shows no exact delivery price, no condition and no delivery place: shipping_price, condition and ships_to are null. A code or URL of a product that does not exist fails with cause "not_found".

### How do I automatically get Bazzar.hr product on bazzar.hr?

Ask an AI agent connected to Reduck to run reduck/bazzar.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/get-product

### Is there a bazzar.hr API to get Bazzar.hr product?

You do not need one. "Get Bazzar.hr product" drives the real bazzar.hr pages in a browser, so it works whether or not bazzar.hr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, coupon, images, prices, rating, seller, reviews, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, price_text, seller_url, description, price_facts, price_label, price_notes, availability, review_count, discount_label, shipping_notes, shipping_price, variants_label, list_price_text, rating_breakdown.

### Do I need to be logged in to bazzar.hr?

No. It only uses pages of bazzar.hr that are reachable without signing in.

### Does it change anything on bazzar.hr, or only read data?

It only reads. It looks things up on bazzar.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bazzar.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bazzar.hr/get-product
