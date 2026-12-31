# Get CarrefourSA product

Automatically get CarrefourSA product on carrefoursa.com. Read one CarrefourSA (carrefoursa.com, the Carrefour of Türkiye) product from its link or its product id, as Search CarrefourSA products returns them: name, brand, price in Turkish lira, pictures, category path, description, features, legal details (ingredients, allergens, origin), nutrition facts, return conditions, rating and stock. price is what every shopper can pay. member_price is the lower price with the shop's loyalty card, with the page's words in member_price_label. coupon is a campaign with a condition, in the page's words: a lower price that asks for other purchases ("175,00 TL: 50 TL ve üzeri alışverişe") or several units ("2 al 1 öde"). availability is "Stokta Yok" when the product is out of stock and null when the page says nothing: it can then be ordered. A product the shop does not sell now has no price. A product whose name ends in "kg" is priced per kilogram. Prices and stock are those of the online store the site gives a visitor with no delivery place: it asks to sign in to choose one, so ships_to, delivery and shipping_price are null. An unknown product fails with cause "not_found". Texts are in Turkish.

- Site: carrefoursa.com
- Address: `reduck/carrefoursa.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefoursa.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/get-product
```

## Input

- `id` (string, optional)
- `url` (string, optional)

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `store` (string | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `features` (array, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `nutrition` (array, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `max_quantity` (number | null, optional)
- `member_price` (number | null, optional)
- `review_count` (integer | null, optional)
- `legal_details` (array, optional)
- `quantity_unit` (string | null, optional)
- `shipping_price` (number | null, optional)
- `return_conditions` (string | null, optional)
- `member_price_label` (string | null, optional)

## FAQ

### What does "Get CarrefourSA product" do?

Read one CarrefourSA (carrefoursa.com, the Carrefour of Türkiye) product from its link or its product id, as Search CarrefourSA products returns them: name, brand, price in Turkish lira, pictures, category path, description, features, legal details (ingredients, allergens, origin), nutrition facts, return conditions, rating and stock. price is what every shopper can pay. member_price is the lower price with the shop's loyalty card, with the page's words in member_price_label. coupon is a campaign with a condition, in the page's words: a lower price that asks for other purchases ("175,00 TL: 50 TL ve üzeri alışverişe") or several units ("2 al 1 öde"). availability is "Stokta Yok" when the product is out of stock and null when the page says nothing: it can then be ordered. A product the shop does not sell now has no price. A product whose name ends in "kg" is priced per kilogram. Prices and stock are those of the online store the site gives a visitor with no delivery place: it asks to sign in to choose one, so ships_to, delivery and shipping_price are null. An unknown product fails with cause "not_found". Texts are in Turkish.

### How do I automatically get CarrefourSA product on carrefoursa.com?

Ask an AI agent connected to Reduck to run reduck/carrefoursa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/get-product

### Is there a carrefoursa.com API to get CarrefourSA product?

You do not need one. "Get CarrefourSA product" drives the real carrefoursa.com pages in a browser, so it works whether or not carrefoursa.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, store, badges, coupon, images, rating, currency, delivery, features, ships_to, variants, condition, nutrition, categories, list_price, unit_price, description, availability, max_quantity, member_price, review_count, legal_details, quantity_unit, shipping_price, return_conditions, member_price_label.

### Do I need to be logged in to carrefoursa.com?

No. It only uses pages of carrefoursa.com that are reachable without signing in.

### Does it change anything on carrefoursa.com, or only read data?

It only reads. It looks things up on carrefoursa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefoursa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefoursa.com/get-product
