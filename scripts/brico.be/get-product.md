# Get Brico.be product

Automatically get Brico.be product on brico.be. Fetch one product of brico.be (the Belgian DIY stores Brico, BricoPlanit and BricoCity) by its id (from Search Brico.be products) or its page link. Returns name, brand, barcode, price in euros, struck-through price, unit price, pictures, stock line, home delivery line and its cost, how many stores have it, seller (Brico or a marketplace partner), rating, review count, the written reviews the page publishes, description, highlights, specifications and colour or size variants with their own ids. price_label says when the price needs the free customer card ("Avec la carte"). zipCode, a Belgian postcode, is set in the page's store finder: stores then lists the stores around it with their distance and stock, and ships_to is the place as the finder names it. Home delivery is the same for all of Belgium. A product that no store holds, such as a partner's, has no store finder: ships_to is then null and stores is empty. An id the site does not know, or a link that leads to another product, fails with an error that says so.

- Site: brico.be
- Address: `reduck/brico.be/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brico.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brico.be/get-product
```

## Input

- `product` (string, required): The product's id (for example 5507823) or the link of its page on www.brico.be.
- `zipCode` (string, optional): A Belgian postcode (for example 4000), set in the page's store finder: gives the stores around it with their stock of the product.
- `language` (string, optional): Language of the page for an id: fr (French) or nl (Dutch). A link keeps its own language.

## Output

- `id` (string, required)
- `ean` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price a shopper without the customer card pays, taxes included. When the page shows a card price, that one is in coupon and card_price.
- `coupon` (string | null, required): The card price as the page shows it, for example "Avec la carte : 149,- (-25%)": holders of Brico's free customer card pay it. Null when the page shows none.
- `images` (array, required)
- `pickup` (string | null, required): How many stores have it, for pickup, as the page says it.
- `rating` (number | null, required): Average out of 5. Null when nobody rated it, or when the reviews did not load.
- `seller` (string | null, required)
- `stores` (array, required): The stores around ships_to, nearest first. Empty without a place.
- `reviews` (array, required): The written reviews the page publishes with the product: the most prominent ones, not all.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line, with its cost and date. Null when the product is not delivered.
- `ships_to` (string | null, required): The place set in the store finder, as it names it, for example "4000, Liège, Belgique". Null without zipCode, or when the page has no store finder.
- `variants` (array, required)
- `condition` (string | null, required): Null: the site names no condition.
- `documents` (array, required)
- `breadcrumb` (array, required)
- `card_price` (number | null, required): The price for holders of the free customer card, from coupon. Null without one.
- `highlights` (array, required)
- `list_price` (number | null, required): The struck-through price, when it is above price. Null otherwise.
- `unit_price` (string | null, required): The price per unit as the page shows it, for example "par m² 14,99".
- `description` (string | null, required)
- `eco_cheques` (boolean, required)
- `price_label` (string | null, required): The label over the price the page draws, for example "Avec la carte" (a card price, then in coupon).
- `availability` (string | null, required): The stock line of home delivery, else the number of stores that have it, else what the page says instead.
- `review_count` (integer | null, required)
- `discount_label` (string | null, required)
- `shipping_price` (number | null, required): The cost of home delivery in Belgium. 0 when the page says it is free. Null when the product is not delivered.
- `specifications` (array, required)
- `list_price_label` (string | null, required): What the page calls the struck-through price, for example "Prix le plus bas (30 j):" (the lowest price of the last 30 days).
- `bricoplanit_price` (number | null, required): The lower price in the BricoPlanit stores, when the page shows one.
- `min_order_quantity` (integer | null, required)

## FAQ

### What does "Get Brico.be product" do?

Fetch one product of brico.be (the Belgian DIY stores Brico, BricoPlanit and BricoCity) by its id (from Search Brico.be products) or its page link. Returns name, brand, barcode, price in euros, struck-through price, unit price, pictures, stock line, home delivery line and its cost, how many stores have it, seller (Brico or a marketplace partner), rating, review count, the written reviews the page publishes, description, highlights, specifications and colour or size variants with their own ids. price_label says when the price needs the free customer card ("Avec la carte"). zipCode, a Belgian postcode, is set in the page's store finder: stores then lists the stores around it with their distance and stock, and ships_to is the place as the finder names it. Home delivery is the same for all of Belgium. A product that no store holds, such as a partner's, has no store finder: ships_to is then null and stores is empty. An id the site does not know, or a link that leads to another product, fails with an error that says so.

### How do I automatically get Brico.be product on brico.be?

Ask an AI agent connected to Reduck to run reduck/brico.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brico.be/get-product

### Is there a brico.be API to get Brico.be product?

You do not need one. "Get Brico.be product" drives the real brico.be pages in a browser, so it works whether or not brico.be offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode, language.

### What does it return?

It returns id, ean, url, name, brand, price, coupon, images, pickup, rating, seller, stores, reviews, currency, delivery, ships_to, variants, condition, documents, breadcrumb, card_price, highlights, list_price, unit_price, description, eco_cheques, price_label, availability, review_count, discount_label, shipping_price, specifications, list_price_label, bricoplanit_price, min_order_quantity.

### Do I need to be logged in to brico.be?

No. It only uses pages of brico.be that are reachable without signing in.

### Does it change anything on brico.be, or only read data?

It only reads. It looks things up on brico.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brico.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brico.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brico.be/get-product
