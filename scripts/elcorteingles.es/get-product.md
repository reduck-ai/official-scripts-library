# Get El Corte Inglés product

Automatically get El Corte Inglés product on elcorteingles.es. Get the full data of one El Corte Inglés Spain product: price, discount, colours, sizes and sellers.

- Site: elcorteingles.es
- Address: `reduck/elcorteingles.es/get-product`
- Updated: 2026-12-20 (v7)
- Author: Reduck AI (reduck)

## About

Give a product id or link. You get the title, brand, barcode number, prices in euros, images, category, description, technical data and each colour and size with its own price and status. It also gives the marketplace sellers' offers when the page lists them. Texts are in Spanish, and ratings are not returned. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elcorteingles.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elcorteingles.es/get-product
```

## Input

- `product` (string, required): El Corte Inglés product id (the product_id of Search El Corte Inglés products, for example A54773733 or MP_0470146_8004399334601), or the product link itself.
- `zipCode` (string, optional): A Spanish postcode (5 digits, e.g. 08001), set as the site's postcode picker does. Without it the site uses no postcode.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros, VAT included, of the colour and size the page shows first.
- `offers` (array, required): The marketplace sellers that offer the version the page shows first, each with its price. Empty when El Corte Inglés sells it alone.
- `rating` (number | null, required): Null: the product page shows no rating.
- `seller` (string | null, required): El Corte Inglés, or the name of the marketplace seller.
- `currency` (string, required): The currency of price, as a code: EUR.
- `delivery` (string | null, required): The first home-delivery option of the page's shipping panel, in Spanish, with its cost, for example "Entrega el jueves, 17 de diciembre - 5,90 €". Null when the page offers no home delivery.
- `ships_to` (string | null, required): The place the shipping panel names, as it writes it ("en 08001", on its 2-hour delivery line once a postcode is set). Null when it names none: delivery is then the site's promise for Spain.
- `variants` (array, required): Every colour and size of the product, each with its own reference. One entry when the product has a single version.
- `condition` (string | null, required): Null: the product page states no condition.
- `requested` (string, required): The product argument as given.
- `product_id` (string, required)
- `availability` (string | null, required): The first home-delivery line of the page, as in delivery. Null when the page offers no home delivery.
- `review_count` (integer | null, required): Null: the product page shows no review count.
- `shipping_price` (number | null, required): The cost of that delivery option in euros; 0 when the page says it is free. Null when the page shows no cost for it.
- `ean` (string | null, optional): EAN barcode of the colour and size the page shows first.
- `brand` (string | null, optional)
- `images` (array, optional): Images of the colour the page shows first.
- `status` (string | null, optional): Status as El Corte Inglés codes it, for example ADD (can be bought).
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional): Category path, in Spanish.
- `list_price` (number | null, optional): Struck-through price in euros, null when none is shown.
- `description` (string | null, optional): Product description as plain text.
- `marketplace` (boolean | null, optional)
- `specifications` (array, optional): Technical data as the site lists it, in Spanish.
- `discount_percentage` (number | null, optional)

## FAQ

### What does "Get El Corte Inglés product" do?

Fetch one El Corte Inglés Spain (elcorteingles.es) product page by product id or product link. Returns name, link, brand, barcode number, price and struck-through price in euros, discount, main image and all images, the site's status code, seller (El Corte Inglés or a marketplace seller), category path, description, technical data, every colour and size with its own reference, price and status, the offers of the marketplace sellers when the page lists them, and the first home-delivery option of the page with its date and cost (delivery, shipping_price: 0 when free, null when the page shows no cost). Optional zipCode: a Spanish postcode, set as the site's postcode picker does; ships_to then gives the place the shipping panel names ("en 08001"), null when it names none. Rating, review count and condition are null: the product page shows none. Texts are in Spanish. An unknown product id or a postcode the site refuses fails with an error that says so.

### How do I automatically get El Corte Inglés product on elcorteingles.es?

Ask an AI agent connected to Reduck to run reduck/elcorteingles.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elcorteingles.es/get-product

### Is there a elcorteingles.es API to get El Corte Inglés product?

You do not need one. "Get El Corte Inglés product" drives the real elcorteingles.es pages in a browser, so it works whether or not elcorteingles.es offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns ean, url, name, brand, price, images, offers, rating, seller, status, currency, delivery, ships_to, variants, condition, image_url, requested, breadcrumb, list_price, product_id, description, marketplace, availability, review_count, shipping_price, specifications, discount_percentage.

### Do I need to be logged in to elcorteingles.es?

No. It only uses pages of elcorteingles.es that are reachable without signing in.

### Does it change anything on elcorteingles.es, or only read data?

It only reads. It looks things up on elcorteingles.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elcorteingles.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elcorteingles.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elcorteingles.es/get-product
