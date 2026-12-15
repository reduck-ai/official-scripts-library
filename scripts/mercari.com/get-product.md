# Get Mercari US item

Automatically get Mercari US item on mercari.com. Read one listing of Mercari US (mercari.com) from its id or its URL: name, description, status (on_sale, or trading or sold_out once bought) and availability (the sold ribbon, else the delivery line), price in US dollars, the earlier price and percent when the seller lowered it, the total with buyer protection and its note, the badge, the coupon Mercari offers on it, condition, brand and category with their ids, size, other attributes, every photo, likes, shipping (price, 0 when free, the Delivery line as the page writes it, who pays, from where, method), whether offers are allowed, the listing dates and the seller (name, rating out of 5 and its count, also given as rating and review_count, sales, ID check, profile). Mercari rates sellers, not items: the item has no review of its own. An id that Mercari does not know is refused with an error that says so. A browser Mercari refuses ends with a blocked error.

- Site: mercari.com
- Address: `reduck/mercari.com/get-product`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercari.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercari.com/get-product
```

## Input

- `id` (string, optional): Mercari item id, for example m69182736847 (id of search-products or list_deals). Give id or url.
- `url` (string, optional): The item's page, for example https://www.mercari.com/us/item/m69182736847/. Give id or url.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, optional): The title of the listing, as the page writes it.
- `size` (string | null, optional): As Mercari writes it, for example 10 (43).
- `brand` (string | null, optional)
- `likes` (integer | null, optional)
- `price` (number | null, optional): In US dollars.
- `title` (string | null, optional)
- `coupon` (object | null, optional): The coupon Mercari offers on the item; null when there is none.
- `images` (array, optional)
- `rating` (number | null, optional): The seller's average rating out of 5, shown beside the seller: Mercari rates sellers, not items. Null when no one rated the seller.
- `seller` (object | null, optional)
- `status` (string | null, optional): Mercari's status of the listing: on_sale, or trading / sold_out once bought.
- `brand_id` (integer | null, optional): search-products takes it in brand_ids.
- `category` (string | null, optional)
- `currency` (string, optional): USD.
- `delivery` (string | null, optional): The Delivery row as the page writes it, for example Free | from Ohio or $4.47 | from Indiana.
- `shipping` (object, optional)
- `condition` (string | null, optional): As Mercari writes it, for example New or Good.
- `image_url` (string | null, optional): The first photo.
- `listed_at` (string | null, optional)
- `attributes` (array, optional): The other details the page lists.
- `deal_label` (string | null, optional): The badge on the photo as Mercari writes it, for example SOLD.
- `list_price` (number | null, optional): The earlier price the page shows crossed out when the seller lowered the price; null when there is none.
- `price_note` (string | null, optional): The line under the price, for example +$5.40 Buyer Protection.
- `updated_at` (string | null, optional)
- `category_id` (integer | null, optional): search-products takes it in category_ids.
- `description` (string | null, optional): The seller's description.
- `total_price` (number | null, optional): The price with buyer protection and shipping, as the page gives it, in US dollars.
- `availability` (string | null, optional): The sold ribbon of a listing no longer for sale (for example SOLD 20m ago), else the delivery line.
- `review_count` (integer | null, optional): The count of the seller's reviews shown beside the stars. Null when there is none.
- `category_path` (array, optional): From the top category to the item's own.
- `offers_allowed` (boolean | null, optional)
- `shipping_price` (number | null, optional): What shipping adds to the price, in US dollars: 0 when the page says Free (the seller pays). Null when the page shows no shipping price.
- `discount_percent` (number | null, optional): The percent off the earlier price, as Mercari gives it; null when the price did not drop.

## FAQ

### What does "Get Mercari US item" do?

Read one listing of Mercari US (mercari.com) from its id or its URL: name, description, status (on_sale, or trading or sold_out once bought) and availability (the sold ribbon, else the delivery line), price in US dollars, the earlier price and percent when the seller lowered it, the total with buyer protection and its note, the badge, the coupon Mercari offers on it, condition, brand and category with their ids, size, other attributes, every photo, likes, shipping (price, 0 when free, the Delivery line as the page writes it, who pays, from where, method), whether offers are allowed, the listing dates and the seller (name, rating out of 5 and its count, also given as rating and review_count, sales, ID check, profile). Mercari rates sellers, not items: the item has no review of its own. An id that Mercari does not know is refused with an error that says so. A browser Mercari refuses ends with a blocked error.

### How do I automatically get Mercari US item on mercari.com?

Ask an AI agent connected to Reduck to run reduck/mercari.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/get-product

### Is there a mercari.com API to get Mercari US item?

You do not need one. "Get Mercari US item" drives the real mercari.com pages in a browser, so it works whether or not mercari.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, size, brand, likes, price, title, coupon, images, rating, seller, status, brand_id, category, currency, delivery, shipping, condition, image_url, listed_at, attributes, deal_label, list_price, price_note, updated_at, category_id, description, total_price, availability, review_count, category_path, offers_allowed, shipping_price, discount_percent.

### Do I need to be logged in to mercari.com?

No. It only uses pages of mercari.com that are reachable without signing in.

### Does it change anything on mercari.com, or only read data?

It only reads. It looks things up on mercari.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercari.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercari.com/get-product
