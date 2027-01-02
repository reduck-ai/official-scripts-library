# Get Delhaize Belgium product

Automatically get Delhaize Belgium product on delhaize.be. Read one product of the Belgian supermarket Delhaize (delhaize.be) from its link or its product number, in Dutch or French: name, brand, size, price in euros, the struck-through price when it is reduced, unit price, promotions as the site writes them ("2de tegen -30%") with their dates and whether they need the SuperPlus card or an online order, pictures, description, ingredients, allergens, nutrition, category path and Nutri-Score. zipCode sets the Belgian delivery postcode: stock is then that of the store that delivers there, ships_to names the postcode and delivery gives the first free slot with its cost. Delivery is in Belgium only, from a minimum order amount. An out-of-stock product has no price, as on the site, and availability is the site's line. The shop shows no customer review on its products. A product that is gone fails with cause "not_found".

- Site: delhaize.be
- Address: `reduck/delhaize.be/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/delhaize.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/delhaize.be/get-product
```

## Input

- `id` (string, optional): The product number, e.g. S2018032200041860099.
- `url` (string, optional): The product's link, as Search Delhaize Belgium products gives it. Its language is the language of the answer.
- `zipCode` (string, optional): A Belgian postcode, e.g. 1000: stock and delivery are then those of the store that delivers there.
- `language` (string, optional): Language of the site when you give an id: Dutch or French.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one item, without the promotions that need the card or a quantity. Null when the page shows none: the product is out of stock.
- `coupon` (string | null, required): What to do to pay less than price, in the site's words: "2de tegen -30% (SuperPlus korting)" needs the free SuperPlus card and two items, "-20% voor 8 Online" eight items in an online order. Null when the page shows none; a promotion for free delivery is in promotions only.
- `images` (array, required)
- `rating` (number | null, required): Null when no one rated it: the shop shows ratings on almost no product.
- `currency` (string | null, required)
- `delivery` (string | null, required): With a postcode: the first free delivery slot there and its cost, or the site's line when it does not deliver there. Null without one.
- `ships_to` (string | null, required): The postcode the site delivers to. Null when none was given.
- `condition` (string | null, required)
- `list_price` (number | null, required): The price the site strikes through. Null when it strikes none.
- `availability` (string | null, required): The stock line when the product is out of stock, else the first delivery slot when a postcode is given. Null otherwise: the page then shows no stock line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the cost depends on the slot chosen, and an order has a minimum amount. delivery gives the cost of the first slot.
- `size` (string | null, optional): What one item holds, as the site writes it ("6 x 1 l", "+/- 350 gr").
- `brand` (string | null, optional)
- `badges` (array, optional)
- `is_bio` (boolean, optional)
- `is_new` (boolean, optional)
- `country` (string | null, optional)
- `details` (array, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `allergens` (array, optional)
- `is_frozen` (boolean, optional)
- `nutrition` (array, optional): The first row names what each value is for.
- `sub_brand` (string | null, optional)
- `breadcrumb` (array, optional)
- `promotions` (array, optional)
- `unit_price` (string | null, optional): The price per kilo, litre or piece, as the page writes it.
- `description` (string | null, optional)
- `ingredients` (string | null, optional)
- `nutri_score` (string | null, optional)
- `is_approximate` (boolean, optional): True for a product sold by weight: the site writes +/- before its price and size.
- `online_exclusive` (boolean, optional)

## FAQ

### What does "Get Delhaize Belgium product" do?

Read one product of the Belgian supermarket Delhaize (delhaize.be) from its link or its product number, in Dutch or French: name, brand, size, price in euros, the struck-through price when it is reduced, unit price, promotions as the site writes them ("2de tegen -30%") with their dates and whether they need the SuperPlus card or an online order, pictures, description, ingredients, allergens, nutrition, category path and Nutri-Score. zipCode sets the Belgian delivery postcode: stock is then that of the store that delivers there, ships_to names the postcode and delivery gives the first free slot with its cost. Delivery is in Belgium only, from a minimum order amount. An out-of-stock product has no price, as on the site, and availability is the site's line. The shop shows no customer review on its products. A product that is gone fails with cause "not_found".

### How do I automatically get Delhaize Belgium product on delhaize.be?

Ask an AI agent connected to Reduck to run reduck/delhaize.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delhaize.be/get-product

### Is there a delhaize.be API to get Delhaize Belgium product?

You do not need one. "Get Delhaize Belgium product" drives the real delhaize.be pages in a browser, so it works whether or not delhaize.be offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode, language.

### What does it return?

It returns id, url, name, size, brand, price, badges, coupon, images, is_bio, is_new, rating, country, details, category, currency, delivery, in_stock, ships_to, allergens, condition, is_frozen, nutrition, sub_brand, breadcrumb, list_price, promotions, unit_price, description, ingredients, nutri_score, availability, review_count, is_approximate, shipping_price, online_exclusive.

### Do I need to be logged in to delhaize.be?

No. It only uses pages of delhaize.be that are reachable without signing in.

### Does it change anything on delhaize.be, or only read data?

It only reads. It looks things up on delhaize.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/delhaize.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delhaize.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/delhaize.be/get-product
