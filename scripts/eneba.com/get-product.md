# Get Eneba product

Automatically get Eneba product on eneba.com. Read one product of Eneba, a marketplace of game keys, gift cards, top-ups and other digital goods, from its URL. price is the offer the page shows first, which can be a featured offer above the lowest price; lowest_price and offers give the others that the page lists before "Load more". Returns name, price and currency, the price before a discount when shown, pictures, rating and its count, the first reviews, delivery line, activation region and whether it can be activated in the country the page names (the browser's), platform, type, genres, languages, publishers, release date, notice, description, cashback, and for gift cards the other values with their price. For a sold-out product, price is null and availability says so. The store adds fees at checkout: its page says the price is not final. country picks the store's region; currency is separate, and both default to what the store gives the browser. ships_to is the store region the page is set to. An unknown product is refused.

- Site: eneba.com
- Address: `reduck/eneba.com/get-product`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eneba.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eneba.com/get-product
```

## Input

- `url` (string, required): The product's page, for example https://www.eneba.com/xbox-minecraft-xbox-one-xbox-series-x-s-xbox-live-key-global, or the last part of that address alone. A link to one seller's offer opens the product.
- `country` (string, optional): Country code (MX) of the store region to browse, from the 54 countries of the store's settings. Any other is refused.
- `currency` (string, optional): Currency code (MXN) to show prices in, from the store's settings.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `type` (string | null, required)
- `price` (number | null, required): The offer the page shows first. Null when sold out.
- `images` (array, required)
- `offers` (array, required): The offers the page lists before "Load more", recommended ones first.
- `rating` (number | null, required): Out of 5. Null when nobody rated it.
- `region` (string | null, required)
- `seller` (string | null, required): The seller of the offer of price. Null when sold out, and for a featured offer, whose seller the page does not name.
- `reviews` (array, required): The reviews the page shows before "Load more".
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `platform` (string | null, required)
- `ships_to` (string | null, required): The store region the page is set to.
- `variants` (array, required): The values of a gift card, this one included. Empty for other products.
- `condition` (string | null, required): Null: digital goods have no condition.
- `activation` (object, required): Whether the product can be activated in the country the page names, which is where the browser is.
- `list_price` (number | null, required): The struck-through price of that offer. Null when the page shows none.
- `availability` (string | null, required): The sold-out line, else the delivery line.
- `lowest_price` (number | null, required): The price the page marks as lowest, from any seller.
- `offers_total` (integer, required): The number of offers the page counts beside the recommended ones.
- `review_count` (integer | null, required): The number of ratings beside the rating.
- `reviews_total` (integer, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `genres` (array, optional)
- `videos` (array, optional)
- `notices` (array, optional)
- `works_on` (array, optional)
- `languages` (array, optional)
- `age_rating` (string | null, optional)
- `breadcrumb` (array, optional)
- `developers` (array, optional)
- `publishers` (array, optional)
- `description` (string | null, optional)
- `release_date` (string | null, optional)
- `wishlist_count` (integer | null, optional)
- `cashback_percent` (number | null, optional): Cashback of the offer of price.
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get Eneba product" do?

Read one product of Eneba, a marketplace of game keys, gift cards, top-ups and other digital goods, from its URL. price is the offer the page shows first, which can be a featured offer above the lowest price; lowest_price and offers give the others that the page lists before "Load more". Returns name, price and currency, the price before a discount when shown, pictures, rating and its count, the first reviews, delivery line, activation region and whether it can be activated in the country the page names (the browser's), platform, type, genres, languages, publishers, release date, notice, description, cashback, and for gift cards the other values with their price. For a sold-out product, price is null and availability says so. The store adds fees at checkout: its page says the price is not final. country picks the store's region; currency is separate, and both default to what the store gives the browser. ships_to is the store region the page is set to. An unknown product is refused.

### How do I automatically get Eneba product on eneba.com?

Ask an AI agent connected to Reduck to run reduck/eneba.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eneba.com/get-product

### Is there a eneba.com API to get Eneba product?

You do not need one. "Get Eneba product" drives the real eneba.com pages in a browser, so it works whether or not eneba.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country, currency.

### What does it return?

It returns id, url, name, type, price, genres, images, offers, rating, region, seller, videos, notices, reviews, currency, delivery, platform, ships_to, variants, works_on, condition, languages, activation, age_rating, breadcrumb, developers, list_price, publishers, description, availability, lowest_price, offers_total, release_date, review_count, reviews_total, shipping_price, wishlist_count, cashback_percent, discount_percent.

### Do I need to be logged in to eneba.com?

No. It only uses pages of eneba.com that are reachable without signing in.

### Does it change anything on eneba.com, or only read data?

It only reads. It looks things up on eneba.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eneba.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eneba.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eneba.com/get-product
