# Get ASKO - NÁBYTEK product

Automatically get ASKO - NÁBYTEK product on asko-nabytek.cz. Read one product of the Czech furniture shop ASKO - NÁBYTEK (asko-nabytek.cz) from its URL or its id (for example 4627885.5): name, brand when the page shows its logo, price in Czech crowns, the crossed-out price with its label, pictures, stock line, the stores where it can be collected at once, badges, category, description, features, dimensions and other specifications, documents, and its options (colour, size, variant) with the link of each. When it is cheaper with a promo code, price is what anyone pays without it, coupon gives the offer in the page's words with its dates, and price_with_code and promo_code give its price and its code. coupon also gives an offer of two for the price of one (1+1), whose code the shop writes only in the first picture. zipCode, a Czech postcode, gives the delivery line for that place (when the shop dispatches it), and ships_to names it; without it the page shows no delivery line. A postcode the shop does not know is refused. The page shows no delivery price, rating or review, so these are null. A product the shop does not have, or a link that opens another product, fails with an error that says so.

- Site: asko-nabytek.cz
- Address: `reduck/asko-nabytek.cz/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asko-nabytek.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/get-product
```

## Input

- `id` (string, optional): The product id, as the page shows it, such as 4627885.5. Used when url is not given.
- `url` (string, optional): The link of the product on asko-nabytek.cz, as Search ASKO - NÁBYTEK products returns it. Give url or id.
- `zipCode` (string, optional): A Czech postcode to deliver to, such as 602 00.

## Output

- `id` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without a promo code.
- `coupon` (string | null, required): The promo code to type to pay less than price, with the price it gives, what it saves and, when the page says so, its dates, in the page's words. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line for the postcode of zipCode, such as Zboží expedujeme do 2 pracovních dní. Null without zipCode, and for a product sold for store pickup only.
- `ships_to` (string | null, required): The postcode, as the page names it. Null without zipCode.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The crossed-out price. Null when the page shows none.
- `availability` (string | null, required): The stock line (Skladem v e-shopu), else the first pickup line, else the delivery line.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `brand` (string | null, optional): The brand whose logo the page shows. Null when it shows none.
- `badges` (array, optional)
- `options` (array, optional): The choices of the page, such as colour or size. Empty when it offers none.
- `summary` (string | null, optional)
- `documents` (array, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `promo_code` (string | null, optional)
- `description` (string | null, optional)
- `stock_lines` (array, optional): Every stock, display and pickup line of the page.
- `pickup_stores` (array, optional): The places where it can be collected at once.
- `discount_label` (string | null, optional): The discount as the page writes it, such as -12%. With a promo code, it is the discount of the code.
- `feature_bullets` (array, optional)
- `price_with_code` (number | null, optional)
- `delivery_message` (string | null, optional): What the page answers to the postcode, also when it says that the product is for store pickup only. Null without zipCode.
- `list_price_label` (string | null, optional): What the shop says the crossed-out price is, such as Nejnižší cena za 30 dní (lowest price of the last 30 days) or Prodejní cena před výprodejem (price before the clearance).

## FAQ

### What does "Get ASKO - NÁBYTEK product" do?

Read one product of the Czech furniture shop ASKO - NÁBYTEK (asko-nabytek.cz) from its URL or its id (for example 4627885.5): name, brand when the page shows its logo, price in Czech crowns, the crossed-out price with its label, pictures, stock line, the stores where it can be collected at once, badges, category, description, features, dimensions and other specifications, documents, and its options (colour, size, variant) with the link of each. When it is cheaper with a promo code, price is what anyone pays without it, coupon gives the offer in the page's words with its dates, and price_with_code and promo_code give its price and its code. coupon also gives an offer of two for the price of one (1+1), whose code the shop writes only in the first picture. zipCode, a Czech postcode, gives the delivery line for that place (when the shop dispatches it), and ships_to names it; without it the page shows no delivery line. A postcode the shop does not know is refused. The page shows no delivery price, rating or review, so these are null. A product the shop does not have, or a link that opens another product, fails with an error that says so.

### How do I automatically get ASKO - NÁBYTEK product on asko-nabytek.cz?

Ask an AI agent connected to Reduck to run reduck/asko-nabytek.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/get-product

### Is there a asko-nabytek.cz API to get ASKO - NÁBYTEK product?

You do not need one. "Get ASKO - NÁBYTEK product" drives the real asko-nabytek.cz pages in a browser, so it works whether or not asko-nabytek.cz offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, options, summary, currency, delivery, ships_to, condition, documents, attributes, breadcrumb, list_price, promo_code, description, stock_lines, availability, review_count, pickup_stores, discount_label, shipping_price, feature_bullets, price_with_code, delivery_message, list_price_label.

### Do I need to be logged in to asko-nabytek.cz?

No. It only uses pages of asko-nabytek.cz that are reachable without signing in.

### Does it change anything on asko-nabytek.cz, or only read data?

It only reads. It looks things up on asko-nabytek.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asko-nabytek.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asko-nabytek.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asko-nabytek.cz/get-product
