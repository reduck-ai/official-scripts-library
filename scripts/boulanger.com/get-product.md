# Get Boulanger product

Automatically get Boulanger product on boulanger.com. Get the details of one Boulanger product: price, list price, rating, availability, seller and technical specs.

- Site: boulanger.com
- Address: `reduck/boulanger.com/get-product`
- Updated: 2026-12-28 (v16)
- Author: Reduck AI (reduck)

## About

Give it the product reference from the Search Boulanger products script. You also get the brand, barcode, condition, images and description. Prices are in euros. An unknown id fails with a clear message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boulanger.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boulanger.com/get-product
```

## Input

- `id` (string, required): Boulanger product reference as Search Boulanger products returns it, for example 1204873, or the link of its page, for example https://www.boulanger.com/ref/1204873.
- `zipCode` (string, optional): A French postcode, for example 13001: the delivery and store lines are those for this place, as Boulanger's delivery picker sets it. Omit for Boulanger's default.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `coupon` (string | null, required): The page's offers that lower what the shopper pays, in French as written, joined with " ; ": a cashback to claim (Offre de remboursement : 30€ remboursés), a discount for Club+/Infinity members, or a credit on their account. Not included in price. Null when the page shows none.
- `offers` (array, required): Every offer the page lists beside the price, as written: the coupons, and rentals and gifts.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `grade` (string | null, optional): The grade of a refurbished offer as the page shows it, for example Bon état or Excellent état. Null for a new product.
- `price` (number | null, optional): Price in euros, before any cashback or member discount of coupon.
- `images` (array, optional)
- `rating` (number | null, optional): Average stars out of 5, null when there are no reviews.
- `seller` (string | null, optional): boulanger, or the marketplace seller. Null only for a product with no offer.
- `currency` (string, optional): The currency of price, as a code: EUR.
- `delivery` (string | null, optional): The home delivery line, in French as the page writes it, with its cost when the page marks it as free: Livraison à domicile OFFERTE : Dès samedi 19 décembre, or Livraison à domicile : Indisponible. Null when the page shows none. Store pickup is in delivery_options.
- `offer_id` (string | null, optional): The offer the page shows, the input of Add to cart. Null only for a product with no offer.
- `ships_to` (string | null, optional): The place the page names for its delivery, as its delivery picker writes it (Marseille 13001), when zipCode set one. Null when the page names none: its lines are then Boulanger's default for France.
- `condition` (string | null, optional): The condition the page shows for the offer, in French, for example Reconditionné. Null for a new product, which shows none.
- `image_url` (string | null, optional)
- `attributes` (array, optional): Technical characteristics, in page order, with the rows the page adds about its services.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Struck-through reference price in euros, null when none is shown.
- `description` (string | null, optional)
- `availability` (string | null, optional): Whether and when the product can be had, in French: the first delivery line of an option that can be had, as the page writes it (Retrait en magasin : Disponible, or Livraison à domicile OFFERTE : Dès samedi 19 décembre when no store has it). When no option can be had, the first line (Retrait en magasin : Indisponible). Null when the page draws no delivery line. Never a button's words.
- `requested_id` (string, optional)
- `review_count` (integer | null, optional): Number of reviews shown beside the rating, null when the page shows none.
- `shipping_price` (number | null, optional): What home delivery adds to price, in euros: 0 when the page marks it as free (Offerte). Null when it is free only with a loyalty program, or when the page shows no delivery price: Boulanger shows the amount of a paid delivery only once the shopper gives an address.
- `delivery_options` (array, optional): Every delivery line of the page, as Boulanger writes it: the delivery mode (Retrait en magasin, Livraison à domicile) and its status (Disponible, Indisponible, Dès demain). Empty when the page shows none.
- `product_condition` (string | null, optional): Boulanger's code for the condition, for example neuf or reconditionne.
- `schema_availability` (string | null, optional): The schema.org availability the page declares in its structured data, for example InStock or OutOfStock.

## FAQ

### What does "Get Boulanger product" do?

Fetch one Boulanger.com product page by its id (the product reference that Search Boulanger products returns, for example 1204873) or its link. Returns name, brand, barcode number, price and struck-through list_price in euros, rating, review_count, availability, delivery, delivery_options, shipping_price, condition, seller, breadcrumb, images, description and the technical characteristics. delivery is the home delivery line in the page's words; availability is the first delivery line of an option that can be had, store pickup or home delivery; delivery_options holds every line. An unknown id fails with an error that says so.

### How do I automatically get Boulanger product on boulanger.com?

Ask an AI agent connected to Reduck to run reduck/boulanger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boulanger.com/get-product

### Is there a boulanger.com API to get Boulanger product?

You do not need one. "Get Boulanger product" drives the real boulanger.com pages in a browser, so it works whether or not boulanger.com offers an API for this.

### What information do I need to provide?

Required: id. Optional: zipCode.

### What does it return?

It returns id, ean, url, name, brand, grade, price, coupon, images, offers, rating, seller, currency, delivery, offer_id, ships_to, condition, image_url, attributes, breadcrumb, list_price, description, availability, requested_id, review_count, shipping_price, delivery_options, product_condition, schema_availability.

### Do I need to be logged in to boulanger.com?

No. It only uses pages of boulanger.com that are reachable without signing in.

### Does it change anything on boulanger.com, or only read data?

It only reads. It looks things up on boulanger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boulanger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boulanger.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boulanger.com/get-product
