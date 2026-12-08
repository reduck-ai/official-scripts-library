# Get Boulanger product

Automatically get Boulanger product on boulanger.com. Get the details of one Boulanger product: price, list price, rating, availability, seller and technical specs.

- Site: boulanger.com
- Address: `reduck/boulanger.com/get-product`
- Updated: 2026-12-07 (v9)
- Author: Reduck AI (reduck)

## About

Give it the product reference from the Search Boulanger products script. You also get the brand, barcode, condition, images and description. Prices are in euros. An unknown id fails with a clear message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boulanger.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boulanger.com/get-product
```

## Input

- `id` (string, required): Boulanger product reference as Search Boulanger products returns it, for example 1204873 (the number in a product URL after /ref/).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, null when there are no reviews.
- `currency` (string, required): The currency of price, as a code: EUR.
- `condition` (string | null, required): The condition the page shows for the offer, in French, for example Reconditionné. Null for a new product, which shows none.
- `attributes` (array, required): Technical characteristics, in page order, with the rows the page adds about its services.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through reference price in euros, null when none is shown.
- `availability` (string | null, required): What the page shows about stock, in French: the first delivery line it draws, its label and its status as written (Retrait en magasin : Disponible, Retrait en magasin : Indisponible). Null when the page draws no delivery line. Never a button's words.
- `requested_id` (string, required)
- `review_count` (integer | null, required): Number of reviews shown beside the rating, null when the page shows none.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `grade` (string | null, optional): The grade of a refurbished offer as the page shows it, for example Bon état or Excellent état. Null for a new product.
- `seller` (string | null, optional): boulanger, or the marketplace seller. Null only for a product with no offer.
- `delivery` (array, optional): Every delivery line of the page, as Boulanger writes it: the delivery mode (Retrait en magasin, Livraison à domicile) and its status (Disponible, Indisponible, Dès demain). Empty when the page shows none.
- `offer_id` (string | null, optional): The offer the page shows, the input of Add to cart. Null only for a product with no offer.
- `image_url` (string | null, optional)
- `description` (string | null, optional)
- `product_condition` (string | null, optional): Boulanger's code for the condition, for example neuf or reconditionne.
- `schema_availability` (string | null, optional): The schema.org availability the page declares in its structured data, for example InStock or OutOfStock.

## FAQ

### What does "Get Boulanger product" do?

Fetch one Boulanger.com product page by its id (the product reference that Search Boulanger products returns, for example 1204873). Returns title, brand, barcode number, price and struck-through list_price in euros, rating, review_count, availability, condition, seller, breadcrumb, images, description and the technical characteristics. An unknown id fails with an error that says so.

### How do I automatically get Boulanger product on boulanger.com?

Ask an AI agent connected to Reduck to run reduck/boulanger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boulanger.com/get-product

### Is there a boulanger.com API to get Boulanger product?

You do not need one. "Get Boulanger product" drives the real boulanger.com pages in a browser, so it works whether or not boulanger.com offers an API for this.

### What information do I need to provide?

Required: id.

### What does it return?

It returns id, ean, url, name, brand, grade, price, images, rating, seller, currency, delivery, offer_id, condition, image_url, attributes, breadcrumb, list_price, description, availability, requested_id, review_count, product_condition, schema_availability.

### Do I need to be logged in to boulanger.com?

No. It only uses pages of boulanger.com that are reachable without signing in.

### Does it change anything on boulanger.com, or only read data?

It only reads. It looks things up on boulanger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boulanger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boulanger.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boulanger.com/get-product
