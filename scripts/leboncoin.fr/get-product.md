# Get Leboncoin product (ad)

Automatically get Leboncoin product (ad) on leboncoin.fr. Read one classified ad of leboncoin.fr from its link or id, as one object: title, full description, price in euros and the price before the drop when the seller lowered it, buyer protection fee, condition, category and every labelled detail of the ad (brand, model, size, mileage...), place, photos, dates, favorites count, the availability status the page shows (for example a purchase in progress), the delivery options with their price and delay, and the seller block: name, type, rating out of 5 and its count, member since, ad count, reply time, last activity and badges. A classified ad has no product reviews: the rating is the seller's. An ad that was removed is refused with a clear error.

- Site: leboncoin.fr
- Address: `reduck/leboncoin.fr/get-product`
- Updated: 2026-12-20 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leboncoin.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/get-product
```

## Input

- `product` (string, required): The ad's link or its numeric id, as search-products returns them (url or id).

## Output

- `id` (string, required)
- `url` (string, required): The ad page.
- `name` (string, required)
- `images` (array, required)
- `seller` (object, required)
- `requested` (string, required): The link or id the caller passed.
- `attributes` (array, required): The details of the ad that the page lists with a label (brand, model, size, mileage...), with the site's key, label and value.
- `delivery_options` (array, required): Each delivery the buyer can choose, cheapest first. Empty when the ad has no delivery (hand delivery only).
- `city` (string | null, optional)
- `price` (number | null, optional): The price the seller asks, in currency. Null when the ad shows no price (a donation, many demands).
- `rating` (number | null, optional): The seller's average rating out of 5, as the seller block of the page shows it. A classified ad has no product reviews: the ratings are those buyers gave the seller. Null when the seller has none.
- `region` (string | null, optional)
- `urgent` (boolean, optional): True when the ad carries the Urgent badge.
- `ad_type` (string | null, optional): offer (something for sale) or demand (someone looking for it), as the site sends it.
- `zipcode` (string | null, optional)
- `currency` (string | null, optional): EUR when the ad has a price.
- `delivery` (string | null, optional): The delivery line of the page, for example "Livraison dès 2,49 €". Null when the ad has no delivery.
- `donation` (boolean, optional): True for an item given for free ("Don").
- `ships_to` (string | null, optional): The place the page names for its delivery. Always null on leboncoin: the ad page lists each carrier at one price for the whole of France and names no place.
- `buyer_fee` (number | null, optional): The buyer protection fee leboncoin adds to an online purchase, in euros, as the ad page gives it ("dès 101,99 €" is price plus this fee). Null when the ad cannot be bought online.
- `condition` (string | null, optional): As the ad states it, for example "Très bon état". Null when the category has none.
- `favorites` (integer | null, optional): How many people saved the ad, as the heart button shows.
- `listed_at` (string | null, optional): When the ad was last published or renewed.
- `shippable` (boolean, optional): True when the seller offers delivery.
- `department` (string | null, optional)
- `list_price` (number | null, optional): The price before the seller lowered it, when the site marks the ad with a price drop. Null otherwise.
- `category_id` (string | null, optional): The category, as search-products takes it.
- `description` (string | null, optional): The full text of the ad.
- `seller_name` (string | null, optional)
- `seller_type` (string | null, optional): private or pro.
- `availability` (string | null, optional): The status the page shows when the item is not freely available, in its words, for example "Achat en cours" (a purchase is in progress) or a reserved or sold status. Null when the page shows none.
- `published_at` (string | null, optional): Paris time, as the site gives it.
- `review_count` (integer | null, optional): The number of ratings the seller received, shown next to the rating.
- `category_name` (string | null, optional)
- `delivery_from` (number | null, optional): The lowest delivery price the page shows ("Livraison dès 2,49 €"), in euros. Null when the ad has no delivery.
- `shipping_price` (number | null, optional): The delivery price the page shows ("Livraison dès 2,49 €"), in euros: its first delivery option. Null when the ad has no delivery.

## FAQ

### What does "Get Leboncoin product (ad)" do?

Read one classified ad of leboncoin.fr from its link or id, as one object: title, full description, price in euros and the price before the drop when the seller lowered it, buyer protection fee, condition, category and every labelled detail of the ad (brand, model, size, mileage...), place, photos, dates, favorites count, the availability status the page shows (for example a purchase in progress), the delivery options with their price and delay, and the seller block: name, type, rating out of 5 and its count, member since, ad count, reply time, last activity and badges. A classified ad has no product reviews: the rating is the seller's. An ad that was removed is refused with a clear error.

### How do I automatically get Leboncoin product (ad) on leboncoin.fr?

Ask an AI agent connected to Reduck to run reduck/leboncoin.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/get-product

### Is there a leboncoin.fr API to get Leboncoin product (ad)?

You do not need one. "Get Leboncoin product (ad)" drives the real leboncoin.fr pages in a browser, so it works whether or not leboncoin.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, city, name, price, images, rating, region, seller, urgent, ad_type, zipcode, currency, delivery, donation, ships_to, buyer_fee, condition, favorites, listed_at, requested, shippable, attributes, department, list_price, category_id, description, seller_name, seller_type, availability, published_at, review_count, category_name, delivery_from, shipping_price, delivery_options.

### Do I need to be logged in to leboncoin.fr?

No. It only uses pages of leboncoin.fr that are reachable without signing in.

### Does it change anything on leboncoin.fr, or only read data?

It only reads. It looks things up on leboncoin.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leboncoin.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leboncoin.fr/get-product
