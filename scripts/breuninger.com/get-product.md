# Get Breuninger product

Automatically get Breuninger product on breuninger.com. Get one product of Breuninger (breuninger.com) by its link or its product id: name, brand, color, price, price before the discount and best price of the last 30 days, stock line, delivery line with its cost, pictures, description, material, care, attributes, manufacturer and breadcrumb. Also every size with its stock, price and delivery time, and every color with its link and price. When the sizes have several prices, price is the lowest one and price_text says so ("ab 87 €"). A link opens one color; pass color_id to open another. country opens the product in the store of another country that Breuninger delivers to, with its prices, currency, delivery cost and language; without it, the store of the link is used, or Germany's. ships_to is the country the page delivers to. Breuninger shows no customer ratings or reviews, so those fields are null. A product that is no longer sold, or that a store does not have, fails with a message that says so.

- Site: breuninger.com
- Address: `reduck/breuninger.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/breuninger.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/breuninger.com/get-product
```

## Input

- `url` (string, optional): Link of the product, as Search Breuninger products gives it. Give this or product_id.
- `country` (string, optional): Country to deliver to, as a code (DE, AT, CH, PL, NL, BE, LU, ES, IT, CZ, DK, SE, RO, FI, SI, EE, LV, LT, IE, PT, GR, HR, BG or SK). Default: the store of the link, else DE.
- `color_id` (string, optional): Color to open, from color_id or colors. The site's first color when omitted.
- `product_id` (string, optional): Product id, for example 1003249143. Give this or url.

## Output

- `url` (string, required)
- `care` (array, required)
- `name` (string, required)
- `brand` (string, required)
- `color` (string | null, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `badges` (array, required)
- `colors` (array, required): Every color of the product. Empty when the page offers no choice of color.
- `coupon` (string | null, required): What the shopper does to pay less than price, in the page's words: each promotion banner of the page (a code to type in the last step of the order, and for whom), then the price with the promotion (Mit Aktionsrabatt: 71,99 €). Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Always null: Breuninger shows no ratings.
- `seller` (string | null, required): What the page says when a partner sells the product (Breuninger Partner). Null for Breuninger's own products.
- `details` (array, required)
- `color_id` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option of the page, with its cost, and its delivery time when the page shows one.
- `material` (array, required)
- `ships_to` (string | null, required): The country of delivery, as the site's picker names it (Deutschland).
- `subtitle` (string | null, required): The second line of the name, as for a perfume (Eau de Parfum Zerstäuber).
- `condition` (string | null, required): Null: Breuninger states no condition.
- `attributes` (object, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The original price that the page shows beside a reduced one. Null when it shows none.
- `price_text` (string | null, required)
- `product_id` (string, required)
- `unit_price` (string | null, required)
- `description` (string | null, required)
- `ingredients` (string | null, required)
- `availability` (string | null, required): The stock line of the page (Sofort lieferbar), or its delivery time when a size is selected.
- `manufacturer` (string | null, required)
- `review_count` (integer | null, required): Always null: Breuninger shows no reviews.
- `discount_label` (string | null, required): The discount, as the page writes it. Null when it writes none.
- `shipping_price` (number | null, required): The cost of the first delivery option of the page, for this product alone.
- `lowest_price_30_days` (number | null, required): The best price of the last 30 days before the reduction (30-Tage-Bestpreis). Null when the page shows none.

## FAQ

### What does "Get Breuninger product" do?

Get one product of Breuninger (breuninger.com) by its link or its product id: name, brand, color, price, price before the discount and best price of the last 30 days, stock line, delivery line with its cost, pictures, description, material, care, attributes, manufacturer and breadcrumb. Also every size with its stock, price and delivery time, and every color with its link and price. When the sizes have several prices, price is the lowest one and price_text says so ("ab 87 €"). A link opens one color; pass color_id to open another. country opens the product in the store of another country that Breuninger delivers to, with its prices, currency, delivery cost and language; without it, the store of the link is used, or Germany's. ships_to is the country the page delivers to. Breuninger shows no customer ratings or reviews, so those fields are null. A product that is no longer sold, or that a store does not have, fails with a message that says so.

### How do I automatically get Breuninger product on breuninger.com?

Ask an AI agent connected to Reduck to run reduck/breuninger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breuninger.com/get-product

### Is there a breuninger.com API to get Breuninger product?

You do not need one. "Get Breuninger product" drives the real breuninger.com pages in a browser, so it works whether or not breuninger.com offers an API for this.

### What information do I need to provide?

Optional: url, country, color_id, product_id.

### What does it return?

It returns url, care, name, brand, color, price, sizes, badges, colors, coupon, images, rating, seller, details, color_id, currency, delivery, material, ships_to, subtitle, condition, attributes, breadcrumb, list_price, price_text, product_id, unit_price, description, ingredients, availability, manufacturer, review_count, discount_label, shipping_price, lowest_price_30_days.

### Do I need to be logged in to breuninger.com?

No. It only uses pages of breuninger.com that are reachable without signing in.

### Does it change anything on breuninger.com, or only read data?

It only reads. It looks things up on breuninger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/breuninger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breuninger.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/breuninger.com/get-product
