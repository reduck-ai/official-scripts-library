# Get Brico Depôt Portugal product

Automatically get Brico Depôt Portugal product on bricodepot.pt. Fetch one product of Brico Depôt Portugal (bricodepot.pt) by its page link or its sku, both returned by Search Brico Depôt Portugal products; the link is faster. Returns name, link, price in euros, regular price before a discount and the saving line, pictures, labels, brand, barcode, seller with its rating line for a marketplace seller, description, specifications, category path, home delivery line, store pickup line and stock counts. For tiles, floors and packs, price is what one box or pack costs, and unit_price is the price per m², piece or kilo that the page shows with it. availability is the online stock line (for example "14 unidades online"), else the store pickup line, else the line that says it is not available. zipCode picks the nearest store, as the site's store picker does: ships_to names that store, and pickup and store_stock are for it. shipping_price is 0 when the page says delivery is free, else null, as the page shows no delivery price. The site shows no product reviews, so rating is null. A link that is not a product page, a product that is gone and an unknown sku fail with an error that says so.

- Site: bricodepot.pt
- Address: `reduck/bricodepot.pt/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricodepot.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/get-product
```

## Input

- `product` (string, required): A product page link, such as https://www.bricodepot.pt/berbequim-compacto-18-v-22-ah-brushless-erbauer-5059340992945, or a sku, such as 5059340992945.
- `zipCode` (string, optional): A Portuguese postcode, for example 4450-565: the nearest store gives the pickup line and store stock.

## Output

- `sku` (string, required)
- `url` (string, required)
- `id` (string, optional)
- `ean` (string | null, optional)
- `name` (string, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in euros of one item, box or pack, taxes included, without the coupon.
- `coupon` (string | null, optional): What to do to pay less than price, in the page's words: the price by quantity, with how many units to buy, the price per unit and for all of them, and where it is applied. For example "3 unidades por: 8,95 €/un. Pack de 3 unidades a 26.85€. Desconto aplicado no carrinho". Null when the page shows none.
- `images` (array, optional)
- `labels` (array, optional)
- `pickup` (string | null, optional): The store pickup line of the page. Null for a product with no store pickup.
- `rating` (number | null, optional): Null when the page shows no rating.
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional): The store or country the page names.
- `condition` (string | null, optional): Null: the site states no condition.
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The price before the discount, for the same item, box or pack. Null when there is no discount.
- `unit_price` (number | null, optional): The price per m², piece or kilo that the page shows beside the pack price.
- `description` (string | null, optional)
- `saving_text` (string | null, optional)
- `store_stock` (integer | null, optional): Units in the store of zipCode. Null without a zipCode.
- `availability` (string | null, optional)
- `online_stock` (integer | null, optional): Units for home delivery. Null when the site gives no count.
- `review_count` (integer | null, optional)
- `seller_rating` (string | null, optional): The rating line of a marketplace seller, for example "84% avaliações positivas".
- `shipping_price` (number | null, optional)
- `can_add_to_cart` (boolean, optional)
- `unit_list_price` (number | null, optional)
- `unit_price_text` (string | null, optional)

## FAQ

### What does "Get Brico Depôt Portugal product" do?

Fetch one product of Brico Depôt Portugal (bricodepot.pt) by its page link or its sku, both returned by Search Brico Depôt Portugal products; the link is faster. Returns name, link, price in euros, regular price before a discount and the saving line, pictures, labels, brand, barcode, seller with its rating line for a marketplace seller, description, specifications, category path, home delivery line, store pickup line and stock counts. For tiles, floors and packs, price is what one box or pack costs, and unit_price is the price per m², piece or kilo that the page shows with it. availability is the online stock line (for example "14 unidades online"), else the store pickup line, else the line that says it is not available. zipCode picks the nearest store, as the site's store picker does: ships_to names that store, and pickup and store_stock are for it. shipping_price is 0 when the page says delivery is free, else null, as the page shows no delivery price. The site shows no product reviews, so rating is null. A link that is not a product page, a product that is gone and an unknown sku fail with an error that says so.

### How do I automatically get Brico Depôt Portugal product on bricodepot.pt?

Ask an AI agent connected to Reduck to run reduck/bricodepot.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/get-product

### Is there a bricodepot.pt API to get Brico Depôt Portugal product?

You do not need one. "Get Brico Depôt Portugal product" drives the real bricodepot.pt pages in a browser, so it works whether or not bricodepot.pt offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, ean, sku, url, name, brand, price, coupon, images, labels, pickup, rating, seller, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, unit_price, description, saving_text, store_stock, availability, online_stock, review_count, seller_rating, shipping_price, can_add_to_cart, unit_list_price, unit_price_text.

### Do I need to be logged in to bricodepot.pt?

No. It only uses pages of bricodepot.pt that are reachable without signing in.

### Does it change anything on bricodepot.pt, or only read data?

It only reads. It looks things up on bricodepot.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricodepot.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricodepot.pt/get-product
