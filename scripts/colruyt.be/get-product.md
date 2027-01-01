# Get Colruyt Belgium product

Automatically get Colruyt Belgium product on colruyt.be. Read one product of the Belgian supermarket Colruyt (colruyt.be) from its link or its product number, in Dutch or French: name, brand, size, price in euros with its unit, the price per kilo, litre or piece, the lower price from a quantity, its promotions with their dates, picture, description, allergens, category path, barcodes, Nutri-Score and Green-score. Promotions need Colruyt's free Xtra card. Price and stock are those of the store Colruyt shows to a visitor who is not signed in, which ships_to names: the site lets only a signed-in customer choose another. When that store does not sell the product, price is null and availability is the page's line ("Niet verkrijgbaar in Ninove"). The site shows no delivery and no customer rating; rating is the score of a newspaper's review for the few products that have one. A product that is gone fails with cause "not_found".

- Site: colruyt.be
- Address: `reduck/colruyt.be/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/colruyt.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/colruyt.be/get-product
```

## Input

- `id` (string, optional): The product number, e.g. 16240.
- `url` (string, optional): The product's link, as Search Colruyt Belgium products gives it, e.g. https://www.colruyt.be/nl/producten/16240. Its language is the language of the answer.
- `language` (string, optional): Language of the site when you give an id: Dutch or French. Each has its own default store.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one price_unit when you buy a single item. Null when the store does not sell the product.
- `coupon` (string | null, required): What to do to pay less than price, in the page's words: the quantity to buy, and for a promotion with the Xtra card its dates ("3+1 GRATIS. Geldig van 16/12/26 t.e.m. 31/12/26 met XTRA", "5,39/st vanaf 3 st"). Null when there is none.
- `images` (array, required)
- `rating` (number | null, required): The score of the newspaper review the site shows, out of rating_max. Null when it shows none.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The store the page names: price and stock are those of this store.
- `condition` (string | null, required)
- `availability` (string | null, required): The page's line when the store does not sell the product. Null when it does: the page then shows no stock line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `size` (string | null, optional): What one item holds, as the site writes it ("600g", "±1kg").
- `brand` (string | null, optional)
- `gtins` (array, optional)
- `is_bio` (boolean, optional)
- `is_new` (boolean, optional)
- `category` (string | null, optional)
- `allergens` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Null: the site shows no price before a discount.
- `price_unit` (string | null, optional): What price is for: piece, or kg for a product sold by weight.
- `promotions` (array, optional): Promotions with the Xtra card.
- `rating_max` (number | null, optional)
- `unit_price` (number | null, optional)
- `description` (array, optional): The lines of the page's product description.
- `green_score` (string | null, optional)
- `nutri_score` (string | null, optional)
- `promo_price` (boolean, optional): True when price is itself a promotional price, which the site draws in red.
- `is_available` (boolean, optional)
- `press_review` (object | null, optional)
- `quantity_price` (object | null, optional): The lower price of one price_unit from a quantity.
- `unit_price_unit` (string | null, optional)

## FAQ

### What does "Get Colruyt Belgium product" do?

Read one product of the Belgian supermarket Colruyt (colruyt.be) from its link or its product number, in Dutch or French: name, brand, size, price in euros with its unit, the price per kilo, litre or piece, the lower price from a quantity, its promotions with their dates, picture, description, allergens, category path, barcodes, Nutri-Score and Green-score. Promotions need Colruyt's free Xtra card. Price and stock are those of the store Colruyt shows to a visitor who is not signed in, which ships_to names: the site lets only a signed-in customer choose another. When that store does not sell the product, price is null and availability is the page's line ("Niet verkrijgbaar in Ninove"). The site shows no delivery and no customer rating; rating is the score of a newspaper's review for the few products that have one. A product that is gone fails with cause "not_found".

### How do I automatically get Colruyt Belgium product on colruyt.be?

Ask an AI agent connected to Reduck to run reduck/colruyt.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/colruyt.be/get-product

### Is there a colruyt.be API to get Colruyt Belgium product?

You do not need one. "Get Colruyt Belgium product" drives the real colruyt.be pages in a browser, so it works whether or not colruyt.be offers an API for this.

### What information do I need to provide?

Optional: id, url, language.

### What does it return?

It returns id, url, name, size, brand, gtins, price, coupon, images, is_bio, is_new, rating, category, currency, delivery, ships_to, allergens, condition, breadcrumb, list_price, price_unit, promotions, rating_max, unit_price, description, green_score, nutri_score, promo_price, availability, is_available, press_review, review_count, quantity_price, shipping_price, unit_price_unit.

### Do I need to be logged in to colruyt.be?

No. It only uses pages of colruyt.be that are reachable without signing in.

### Does it change anything on colruyt.be, or only read data?

It only reads. It looks things up on colruyt.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/colruyt.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/colruyt.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/colruyt.be/get-product
