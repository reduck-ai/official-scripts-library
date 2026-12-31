# Get Chemist Warehouse NZ product

Automatically get Chemist Warehouse NZ product on chemistwarehouse.co.nz. Get one product of Chemist Warehouse New Zealand from its URL or its id: name, supplier, price in New Zealand dollars, the "Why Pay" price, pictures, stock line, delivery line, badges, category path, the text sections of the page (general information, warnings, ingredients, directions), its variants with their ids, the larger size the page offers with its price, the rating with its breakdown and the reviews the page shows first. With zipCode, a New Zealand postcode, it also searches the Click & Collect panel and returns the pickup stores near it, each with its availability for this product; this takes longer. A product the shop no longer sells is refused with an error that says so.

- Site: chemistwarehouse.co.nz
- Address: `reduck/chemistwarehouse.co.nz/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chemistwarehouse.co.nz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/get-product
```

## Input

- `url` (string, required): The product's URL, as search-products gives it, or its id alone (96196).
- `zipCode` (string, optional): A New Zealand postcode (6011), to list the Click & Collect stores near it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `badges` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price. Null when the page shows none.
- `images` (array, required): Empty for a prescription medicine: its page shows none.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it, and on a medicine, whose page shows no reviews.
- `details` (array, required): The text sections of the page.
- `reviews` (array | null, required): The reviews the page shows first, highest rating first. Null when the page shows no reviews, as on a medicine, or when not_read names them.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, with its condition. Null for a product sold in store only.
- `not_read` (array, required): The parts of the page that this run could not read (rating, reviews, variants, larger_size), each with the reason. Their fields are null. Empty when all were read.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `supplier` (string | null, required)
- `variants` (array | null, required): Every variant of the product, this one included. Empty when it has none. Null when not_read names them.
- `condition` (string | null, required): Null: the shop states none.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The price of the "Why Pay" line. Null when the page shows none.
- `price_note` (string | null, required): The words under the price of a prescription medicine ("NON-SUBSIDISED PRICE"). Null on other products.
- `price_text` (string | null, required)
- `product_id` (string | null, required): The "Product ID" the page shows. It is not the id of the URL.
- `larger_size` (object | null, required): The larger size the page offers under "Upsize". Null when it offers none, or when not_read names it.
- `availability` (string | null, required): The stock line of the page, else its delivery line.
- `review_count` (integer | null, required)
- `pickup_stores` (array | null, required): The Click & Collect stores near zipCode, nearest first. Null without zipCode, and for a prescription medicine, whose page has no store finder.
- `important_note` (string | null, required): What the shop needs before it ships a prescription medicine. Null on other products.
- `medicine_class` (string | null, required): How the page classes a medicine ("Pharmacy Only Medication", "Prescription Required"). Null on other products.
- `shipping_price` (number | null, required): 0 when the page gives free shipping for this product. Null when delivery is free only above an order amount.
- `list_price_text` (string | null, required)
- `rating_breakdown` (array | null, required)

## FAQ

### What does "Get Chemist Warehouse NZ product" do?

Get one product of Chemist Warehouse New Zealand from its URL or its id: name, supplier, price in New Zealand dollars, the "Why Pay" price, pictures, stock line, delivery line, badges, category path, the text sections of the page (general information, warnings, ingredients, directions), its variants with their ids, the larger size the page offers with its price, the rating with its breakdown and the reviews the page shows first. With zipCode, a New Zealand postcode, it also searches the Click & Collect panel and returns the pickup stores near it, each with its availability for this product; this takes longer. A product the shop no longer sells is refused with an error that says so.

### How do I automatically get Chemist Warehouse NZ product on chemistwarehouse.co.nz?

Ask an AI agent connected to Reduck to run reduck/chemistwarehouse.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/get-product

### Is there a chemistwarehouse.co.nz API to get Chemist Warehouse NZ product?

You do not need one. "Get Chemist Warehouse NZ product" drives the real chemistwarehouse.co.nz pages in a browser, so it works whether or not chemistwarehouse.co.nz offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, price, badges, coupon, images, rating, details, reviews, currency, delivery, not_read, ships_to, supplier, variants, condition, breadcrumb, list_price, price_note, price_text, product_id, larger_size, availability, review_count, pickup_stores, important_note, medicine_class, shipping_price, list_price_text, rating_breakdown.

### Do I need to be logged in to chemistwarehouse.co.nz?

No. It only uses pages of chemistwarehouse.co.nz that are reachable without signing in.

### Does it change anything on chemistwarehouse.co.nz, or only read data?

It only reads. It looks things up on chemistwarehouse.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chemistwarehouse.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chemistwarehouse.co.nz/get-product
