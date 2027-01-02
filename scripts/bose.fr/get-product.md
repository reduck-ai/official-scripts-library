# Get Bose France product

Automatically get Bose France product on bose.fr. Read one product of Bose's French store (bose.fr) from its URL or its product id (e.g. QC2G-HEADPHONEARN, or a SET-... bundle). Returns name, product and variant ids, URL, the price and the price before a discount in euros, the eco-participation included, badges, the offers and coupons the page shows with their conditions (such as 10% off a first purchase), stock, condition (Remis à neuf), shipping price and terms, the delivery date for a French postcode, rating and review count, breadcrumb, pictures, color and model options with those out of stock, description, the specification table, and the reviews the page shows. An unknown id, or a link that lands on another product, is refused.

- Site: bose.fr
- Address: `reduck/bose.fr/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.fr/get-product
```

## Input

- `url` (string, optional): Product page on www.bose.fr, e.g. a url from search-products or list_deals (it can carry a color).
- `zipCode` (string, optional): French postcode to deliver to. Default 75001 (Paris).
- `product_id` (string, optional): Bose product id, e.g. QC2G-HEADPHONEARN or SET-QC2G-CUSHIONKIT. Give url or product_id.

## Output

- `url` (string, required): The product page read.
- `name` (string | null, required)
- `price` (number | null, required): Current price shown, in euros, without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Obtenez 10 % de réduction sur votre premier achat ! ...". Several are separated by " | ". Null when the page shows none, or only one whose terms exclude the product (refurbished, aviation, made with a partner).
- `images` (array, required): Pictures of the gallery, in page order.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `options` (array, required): The variant pickers. Empty when the product has none.
- `reviews` (array, required): The reviews the page shows first (up to 5).
- `currency` (string | null, required): EUR. Null when there is no price.
- `delivery` (string | null, required): The delivery date line for the postcode, else the page's free delivery line, in its words. Null when the page shows none.
- `in_stock` (boolean, required): True when the page lets the variant shown be added to the cart.
- `ships_to` (string | null, required): The postcode the page names for its delivery date. Null when it shows no date.
- `condition` (string | null, required): Remis à neuf, in the page's words. Null when it shows none.
- `requested` (string, required): The url or product_id passed in.
- `attributes` (object, required): Rows of the specification table, name to value.
- `list_price` (number | null, required): Crossed-out price shown, in euros. Null when the page crosses out none.
- `product_id` (string, required): Bose product id, as the page's address gives it.
- `variant_id` (string | null, required): Id of the variant the page shows.
- `availability` (string | null, required): The stock line of the variant shown (En rupture de stock), else the delivery date line. Null when the page shows neither: see in_stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free for this price. Null when it shows no delivery price for it (under the minimum order).
- `badges` (array, optional): Labels above the name, in the store's words, e.g. Offre spéciale.
- `breadcrumb` (array, optional): Category path of the page.
- `deal_label` (string | null, optional): The offer message under the price. Null when none.
- `price_text` (string | null, optional): Current price as the page writes it.
- `description` (string | null, optional)
- `shipping_terms` (string | null, optional): The page's delivery terms, with the minimum order for free delivery.
- `list_price_text` (string | null, optional): Crossed-out price as the page writes it.
- `eco_participation` (string | null, optional): The recycling fee included in the price, as the page writes it. Null when it shows none.

## FAQ

### What does "Get Bose France product" do?

Read one product of Bose's French store (bose.fr) from its URL or its product id (e.g. QC2G-HEADPHONEARN, or a SET-... bundle). Returns name, product and variant ids, URL, the price and the price before a discount in euros, the eco-participation included, badges, the offers and coupons the page shows with their conditions (such as 10% off a first purchase), stock, condition (Remis à neuf), shipping price and terms, the delivery date for a French postcode, rating and review count, breadcrumb, pictures, color and model options with those out of stock, description, the specification table, and the reviews the page shows. An unknown id, or a link that lands on another product, is refused.

### How do I automatically get Bose France product on bose.fr?

Ask an AI agent connected to Reduck to run reduck/bose.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.fr/get-product

### Is there a bose.fr API to get Bose France product?

You do not need one. "Get Bose France product" drives the real bose.fr pages in a browser, so it works whether or not bose.fr offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, product_id.

### What does it return?

It returns url, name, price, badges, coupon, images, rating, options, reviews, currency, delivery, in_stock, ships_to, condition, requested, attributes, breadcrumb, deal_label, list_price, price_text, product_id, variant_id, description, availability, review_count, shipping_price, shipping_terms, list_price_text, eco_participation.

### Do I need to be logged in to bose.fr?

No. It only uses pages of bose.fr that are reachable without signing in.

### Does it change anything on bose.fr, or only read data?

It only reads. It looks things up on bose.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.fr/get-product
