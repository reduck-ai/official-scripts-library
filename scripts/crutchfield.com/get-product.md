# Get a Crutchfield product

Automatically get a Crutchfield product on crutchfield.com. Read one Crutchfield.com product page from its link or its item number (as Search Crutchfield products and List Crutchfield deals return them): item number, name, subtitle, variation, brand, manufacturer part number, UPC, category, price and price before a reduction (numbers and as the page writes them), savings label and the line under it, unit (each, pair), availability, condition (open box, scratch and dent), delivery line, shipping price and the place it ships to, rating and review count, pictures, highlights, what is in the box, the overview and details text, dimensions and weight, and every variant (color, finish) with its item number, link, price and stock. Pass zipCode to see delivery for a place in the United States, Puerto Rico or another US territory. An item number alone gives the new item; the link of an open box or scratch and dent offer gives that offer. Reviews are not on the product page as it loads. An item number or a zip code Crutchfield does not know fails with an error that says so.

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/get-product
```

## Input

- `sku` (string, optional): Crutchfield item number (the id after p_ in a product link), e.g. 109FLIP7BK. Give url or sku.
- `url` (string, optional): Link of the Crutchfield product page, e.g. https://www.crutchfield.com/p_109FLIP7BK/JBL-Flip-7-Black.html. Give url or sku.
- `zipCode` (string, optional): Zip code to deliver to, in the United States, Puerto Rico or another US territory, e.g. 98101 or 00907. Without it, Crutchfield picks the place from the browser's address.

## Output

- `sku` (string, required): Crutchfield item number of the product shown.
- `url` (string, required): Link of the product page.
- `gtin` (string | null, optional): UPC/GTIN the page declares.
- `name` (string | null, optional): Product name as the page writes it.
- `unit` (string | null, optional): What the price is for when the page says it, e.g. pair or each.
- `brand` (string | null, optional): Brand.
- `price` (number | null, optional): Price in US dollars; null when the page shows no amount.
- `title` (string | null, optional): Product title, the same as name.
- `coupon` (string | null, optional): The offers Crutchfield shows beside the price, in its words, separated by "; ": what to buy with the product to save, e.g. Save $100 with select Sony 4K TVs; Save $100 on a Sony BRAVIA Theater Sub bundle. Null when it shows none.
- `images` (array, optional): Pictures of the product.
- `rating` (number | null, optional): Average rating out of 5.
- `details` (string | null, optional): Details text of the page (features and specifications), as plain text.
- `category` (string | null, optional): Crutchfield category of the product.
- `currency` (string, optional): USD.
- `delivery` (string | null, optional): Delivery line as the page writes it, e.g. Free shipping, Free freight shipping to Washington, Ships free from manufacturer, Does not ship to PR, or Fast, free shipping to PA on orders $50+ for an item under $50.
- `mfr_part` (string | null, optional): Manufacturer part number.
- `overview` (string | null, optional): Overview text of the page (Crutchfield's own write-up), as plain text.
- `ships_to` (string | null, optional): Place the page delivers to, as Crutchfield names it: Seattle, WA (98101) for a zip code, else the state it picked, e.g. PA. Null when the page names none.
- `subtitle` (string | null, optional): Short description under the title.
- `variants` (array, optional): Every variant of the product (colors, finishes), this one included; empty when it has none.
- `condition` (string | null, optional): Condition as the page writes it, e.g. Open Box or Scratch & Dent; null when it shows none, as for a new item.
- `image_url` (string | null, optional): Main picture.
- `variation` (string | null, optional): Variation of this product (color, finish), when the page names one.
- `dimensions` (object, optional): Width, height, depth and weight as the page declares them, as text.
- `highlights` (array, optional): Highlights listed at the top of the page.
- `in_the_box` (array, optional): What is in the box.
- `list_price` (number | null, optional): Price before a reduction in US dollars, when the page shows one.
- `price_label` (string | null, optional): Price as the page writes it.
- `availability` (string | null, optional): Stock line as the page writes it, with the date a backorder is expected, e.g. In stock or On backorder—Expected: 1/29/2027; the delivery line for an item that shows no stock line.
- `review_count` (integer | null, optional): Number of reviews.
- `savings_note` (string | null, optional): Line the page shows under the savings: the end of the deal (ends 12/6) or its kind (Package discount).
- `stock_status` (string | null, optional): Stock status alone, e.g. In stock.
- `discount_label` (string | null, optional): Savings label as the page writes it, e.g. Sale: $200.00 off.
- `shipping_price` (number | null, optional): 0 when the page says shipping is free; null when it shows no price, or one that depends on a minimum order.
- `list_price_label` (string | null, optional): Price before a reduction as the page writes it.
- `declared_condition` (string | null, optional): Condition code the page declares, e.g. NewCondition or UsedCondition.
- `declared_availability` (string | null, optional): Availability code the page declares, e.g. InStock, BackOrder, OutOfStock.

## FAQ

### What does "Get a Crutchfield product" do?

Read one Crutchfield.com product page from its link or its item number (as Search Crutchfield products and List Crutchfield deals return them): item number, name, subtitle, variation, brand, manufacturer part number, UPC, category, price and price before a reduction (numbers and as the page writes them), savings label and the line under it, unit (each, pair), availability, condition (open box, scratch and dent), delivery line, shipping price and the place it ships to, rating and review count, pictures, highlights, what is in the box, the overview and details text, dimensions and weight, and every variant (color, finish) with its item number, link, price and stock. Pass zipCode to see delivery for a place in the United States, Puerto Rico or another US territory. An item number alone gives the new item; the link of an open box or scratch and dent offer gives that offer. Reviews are not on the product page as it loads. An item number or a zip code Crutchfield does not know fails with an error that says so.

### How do I automatically get a Crutchfield product on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/get-product

### Is there a crutchfield.com API to get a Crutchfield product?

You do not need one. "Get a Crutchfield product" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, zipCode.

### What does it return?

It returns sku, url, gtin, name, unit, brand, price, title, coupon, images, rating, details, category, currency, delivery, mfr_part, overview, ships_to, subtitle, variants, condition, image_url, variation, dimensions, highlights, in_the_box, list_price, price_label, availability, review_count, savings_note, stock_status, discount_label, shipping_price, list_price_label, declared_condition, declared_availability.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It only reads. It looks things up on crutchfield.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/get-product
