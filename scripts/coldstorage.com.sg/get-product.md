# Get Cold Storage product

Automatically get Cold Storage product on coldstorage.com.sg. Reads one product of Cold Storage Singapore (coldstorage.com.sg) from its slug (as search-products and list_deals return it) or the link of its page. Returns its product id, item code, name, pack size, country of origin and storage, the price of one item in Singapore dollars and the price before the discount when the page strikes one out, the multi-buy offer in coupon (for example "Any 2 @ $8.80"), the gift offer with its condition, the promotion as the site writes it, the container deposit added to the price, the availability ("Sold Out", else the delivery line of the page), the delivery line of the site, halal and exclusive brand marks, the description, the breadcrumb and every picture of the gallery. The site shows no rating, review, condition, delivery price or delivery place: these fields are null. An unknown product fails with an error that the user can fix.

- Site: coldstorage.com.sg
- Address: `reduck/coldstorage.com.sg/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coldstorage.com.sg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/get-product
```

## Input

- `product` (string, required): The slug of the product (oatly-barista-1l), as search-products and list_deals return it, or the link of its page (https://coldstorage.com.sg/product/oatly-barista-1l).

## Output

- `sku` (string | null, required): The item code the page shows.
- `url` (string, required)
- `name` (string, required)
- `note` (string | null, required): The extra note of the site on the product.
- `size` (string | null, required): The pack size, as the page writes it ("6 x 200ml").
- `slug` (string, required): The id of the product in its link.
- `halal` (boolean, required): True when the site marks the product halal.
- `price` (number | null, required): The price of one item the page shows, in SGD, without the container deposit.
- `images` (array, required): Every picture of the gallery, main picture first.
- `labels` (array, required): The labels the page shows over the product name.
- `country` (string | null, required)
- `storage` (string | null, required): How the product is kept, as the page writes it ("Ambient", "Chilled", "Frozen").
- `currency` (string, required)
- `in_stock` (boolean, required): False when the page marks the product sold out.
- `free_gift` (boolean, required): True when the product comes with a free gift.
- `freshness` (string | null, required): The freshness note of the site. Null when it has none.
- `image_url` (string | null, required): The main picture.
- `multi_buy` (boolean, required): True when the promotion is a mix and match offer on several items ("Any 2 @ $8.80"): price stays the price of one item.
- `breadcrumb` (array, required): The path the page shows above the product.
- `list_price` (number | null, required): The regular price the page strikes out, in SGD. Null when the product is not reduced.
- `price_text` (string | null, required)
- `product_id` (integer, required): The id of the product in the Cold Storage catalogue.
- `description` (string | null, required): The description of the product, as text. Null when the page has none.
- `availability` (string | null, required): "Sold Out" when the page marks the product so, else the delivery line of the page. Null when the page shows neither.
- `promotion_id` (integer | null, required): The id of the promotion of the product. Products with the same id share one offer.
- `delivery_type` (string | null, required): How the site delivers the product, for example "Normal".
- `average_weight` (string | null, required): The average weight of a product sold by weight, as the site gives it. Null for other products.
- `discount_label` (string | null, required): The promotion of the product, as the site writes it, for example "6% off" or "Any 2 @ $8.80". Null when it has none.
- `exclusive_brand` (boolean, required): True when the site marks the brand as exclusive to Cold Storage.
- `list_price_text` (string | null, required)
- `container_deposit` (number | null, required): The beverage container deposit (BCRS) added to the price, in SGD. Null when there is none.
- `short_description` (string | null, required)
- `coupon` (string | null, optional): What to buy to pay less than price, as the page writes it, for example "Any 2 @ $5.00" (2 items for $5.00). Null when the page shows no such offer.
- `rating` (number | null, optional): Always null: the site shows no rating.
- `delivery` (string | null, optional): The delivery line of the page, for example "Free delivery on orders over $80". Null when the page shows none.
- `ships_to` (string | null, optional): Always null: the page names no place, its delivery line is for all of Singapore.
- `condition` (string | null, optional): Always null: the site shows no condition.
- `gift_offer` (string | null, optional): The gift the page offers with the product and its condition, for example a gift with a minimum spend. Null when the page shows none.
- `review_count` (integer | null, optional): Always null: the site shows no review.
- `stock_status` (string | null, optional): The stock status in the site's data, for example "In Stock" or "Out of Stock".
- `shipping_price` (number | null, optional): Always null: the site shows no delivery price on a product, only the basket from which delivery is free (see delivery).

## FAQ

### What does "Get Cold Storage product" do?

Reads one product of Cold Storage Singapore (coldstorage.com.sg) from its slug (as search-products and list_deals return it) or the link of its page. Returns its product id, item code, name, pack size, country of origin and storage, the price of one item in Singapore dollars and the price before the discount when the page strikes one out, the multi-buy offer in coupon (for example "Any 2 @ $8.80"), the gift offer with its condition, the promotion as the site writes it, the container deposit added to the price, the availability ("Sold Out", else the delivery line of the page), the delivery line of the site, halal and exclusive brand marks, the description, the breadcrumb and every picture of the gallery. The site shows no rating, review, condition, delivery price or delivery place: these fields are null. An unknown product fails with an error that the user can fix.

### How do I automatically get Cold Storage product on coldstorage.com.sg?

Ask an AI agent connected to Reduck to run reduck/coldstorage.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/get-product

### Is there a coldstorage.com.sg API to get Cold Storage product?

You do not need one. "Get Cold Storage product" drives the real coldstorage.com.sg pages in a browser, so it works whether or not coldstorage.com.sg offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns sku, url, name, note, size, slug, halal, price, coupon, images, labels, rating, country, storage, currency, delivery, in_stock, ships_to, condition, free_gift, freshness, image_url, multi_buy, breadcrumb, gift_offer, list_price, price_text, product_id, description, availability, promotion_id, review_count, stock_status, delivery_type, average_weight, discount_label, shipping_price, exclusive_brand, list_price_text, container_deposit, short_description.

### Do I need to be logged in to coldstorage.com.sg?

No. It only uses pages of coldstorage.com.sg that are reachable without signing in.

### Does it change anything on coldstorage.com.sg, or only read data?

It only reads. It looks things up on coldstorage.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coldstorage.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coldstorage.com.sg/get-product
