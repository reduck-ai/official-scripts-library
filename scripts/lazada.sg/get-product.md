# Get Lazada Singapore product

Automatically get Lazada Singapore product on lazada.sg. Read one product of Lazada Singapore from its URL or its item id, with an optional SKU id to read one variant. Returns its name, brand, price and price before discount in SGD with the discount label, stock text, rating with the count per star, category path, pictures, highlights, description, specification rows, the variant options and every variant with its SKU id and URL, the seller, the delivery options with their fee and time, the return policy, the promotions and vouchers, and the reviews that the product page shows first (5) with the number of review pages.

- Site: lazada.sg
- Address: `reduck/lazada.sg/get-product`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.sg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.sg/get-product
```

## Input

- `url` (string, optional): The URL of the product page, as search-products and list_deals return it, for example https://www.lazada.sg/products/pdp-i324002223.html. Give url or item_id.
- `sku_id` (string, optional): The SKU id of one variant, the number after -s in the URL. Without it, the product page shows its default variant.
- `item_id` (string, optional): The Lazada item id, the number after -i in the URL of the product. Give url or item_id.

## Output

- `url` (string, required): The page of the variant read.
- `name` (string | null, required): The title of the product.
- `price` (number | null, required): The price the page draws, in currency: the voucher price when the page shows "buy it now with $x off", else the sale price.
- `images` (array, required): The pictures of the gallery of the variant.
- `sku_id` (string, required): The SKU id of the variant the page shows; price, stock, pictures, attributes, delivery and promotions are those of this variant.
- `item_id` (string, required): The item id of the page read.
- `reviews` (array, required): The reviews the product page shows first. get-product-reviews reads the others.
- `currency` (string | null, required): ISO 4217 code of the prices (SGD).
- `requested_item_id` (string, required): The item id the caller asked for.
- `brand` (string | null, optional): The brand as the page shows it.
- `rating` (number | null, optional): The average rating out of 5.
- `seller` (object | null, optional): The seller of the product.
- `options` (array, optional): The variant picker: each dimension with its values.
- `delivery` (array, optional): The delivery options of the variant.
- `discount` (string | null, optional): The discount label of the page, for example -8%.
- `brand_url` (string | null, optional): The brand page on Lazada.
- `condition` (string | null, optional): The Condition row of the specifications, for example "New". Null when the page shows none.
- `image_url` (string | null, optional): The main picture of the variant.
- `attributes` (object, optional): The specification rows of the variant (Brand, Model, Material...).
- `breadcrumb` (array, optional): The category path, as the page shows it (its last item is the product).
- `highlights` (string | null, optional): The highlights block, as text.
- `list_price` (number | null, optional): The struck-through price before the discount, in currency. Null when the page shows none.
- `price_text` (string | null, optional): The price as the page draws it.
- `promotions` (array, optional): The promotions and vouchers of the page.
- `sale_price` (number | null, optional): The sale price before the voucher of coupon_text, in currency.
- `stock_text` (string | null, optional): The stock message of the page, for example "Almost sold out, buy now!". Null when the page shows none.
- `variations` (array, optional): Every variant, with its SKU id, its URL and its value for each dimension.
- `box_content` (string | null, optional): What is in the box, as the page writes it.
- `category_id` (string | null, optional): The Lazada id of the category of the product.
- `coupon_text` (string | null, optional): The voucher line under the price, for example "buy it now with $3.19 off". Null when the page shows none.
- `description` (string | null, optional): The product description, as text.
- `availability` (string | null, optional): The stock line of the page ("Almost sold out, buy now!") when it shows one, else the line of its first delivery option ("Guaranteed by 22-24 Dec"). Null when the page shows neither.
- `max_quantity` (integer | null, optional): The largest quantity the quantity box takes for this variant.
- `review_count` (integer | null, optional): The number of ratings.
- `return_policy` (array, optional): The return and warranty lines of the page.
- `shipping_price` (number | null, optional): The fee of the first delivery option, in currency: 0 when the page says Free. Null when the page shows no delivery fee or one that is not a plain amount.
- `list_price_text` (string | null, optional): The price before the discount as the page writes it.
- `rating_breakdown` (object | null, optional): The number of ratings per star, for example {"5_star": 1453}. Null when the page gives no count per star.
- `reviews_total_pages` (integer | null, optional): The number of pages of reviews on the product page. Null when the product has no review.

## FAQ

### What does "Get Lazada Singapore product" do?

Read one product of Lazada Singapore from its URL or its item id, with an optional SKU id to read one variant. Returns its name, brand, price and price before discount in SGD with the discount label, stock text, rating with the count per star, category path, pictures, highlights, description, specification rows, the variant options and every variant with its SKU id and URL, the seller, the delivery options with their fee and time, the return policy, the promotions and vouchers, and the reviews that the product page shows first (5) with the number of review pages.

### How do I automatically get Lazada Singapore product on lazada.sg?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/get-product

### Is there a lazada.sg API to get Lazada Singapore product?

You do not need one. "Get Lazada Singapore product" drives the real lazada.sg pages in a browser, so it works whether or not lazada.sg offers an API for this.

### What information do I need to provide?

Optional: url, sku_id, item_id.

### What does it return?

It returns url, name, brand, price, images, rating, seller, sku_id, item_id, options, reviews, currency, delivery, discount, brand_url, condition, image_url, attributes, breadcrumb, highlights, list_price, price_text, promotions, sale_price, stock_text, variations, box_content, category_id, coupon_text, description, availability, max_quantity, review_count, return_policy, shipping_price, list_price_text, rating_breakdown, requested_item_id, reviews_total_pages.

### Do I need to be logged in to lazada.sg?

No. It only uses pages of lazada.sg that are reachable without signing in.

### Does it change anything on lazada.sg, or only read data?

It only reads. It looks things up on lazada.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.sg/get-product
