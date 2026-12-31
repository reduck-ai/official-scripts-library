# Get Allegro Lokalnie ad

Automatically get Allegro Lokalnie ad on allegrolokalnie.pl. Fetch one ad of Allegro Lokalnie (allegrolokalnie.pl), Allegro's classifieds site, by its link (the url of Search Allegro Lokalnie ads) or its slug (the part after /oferta/). Returns id, name, url, price, list_price (the earlier price when the seller lowered it) and discount_label, currency, images, availability (the stock line, such as "dostępnych 5 szt.", else the first delivery option), condition, offer_type, price_negotiable, delivery_options (each with its price and its price with Allegro Smart), delivery and shipping_price (the first delivery option that is not a pickup), seller (name, type, time on Allegro, last seen), location, badges, params, description, category_path, and the auction end for an auction. rating and review_count are null: an ad shows no product rating. ships_to is null: the site names no delivery place. Prices are in Polish zloty (PLN), text in Polish. Offers of allegro.pl that the search lists link to allegro.pl: use the allegro.pl scripts for them. An ad that does not exist or was removed fails with an error that says so.

- Site: allegrolokalnie.pl
- Address: `reduck/allegrolokalnie.pl/get-product`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allegrolokalnie.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allegrolokalnie.pl/get-product
```

## Input

- `url` (string, required): The ad's link (https://allegrolokalnie.pl/oferta/<slug>), or its slug alone.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): In zloty; for an auction, its current bid.
- `coupon` (string | null, required): Null: an ad page shows no coupon or voucher.
- `images` (array, required)
- `rating` (number | null, required): Null: an ad shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): That delivery option with its price, as the page writes them ("Allegro One Box 10,49 zł").
- `ships_to` (string | null, required): Null: the site names no delivery place.
- `condition` (string | null, required): The condition badge as the page writes it ("STAN: NOWY").
- `availability` (string | null, required): The stock line as the page writes it ("dostępnych 5 szt."), else the first delivery option with its price.
- `review_count` (integer | null, required): Null: an ad shows no review count.
- `shipping_price` (number | null, required): The price of the first delivery option that is not a pickup, in zloty. Null when the ad offers pickup only.
- `id` (string | null, optional)
- `badges` (array, optional)
- `params` (array, optional)
- `seller` (object | null, optional)
- `location` (string | null, optional): The town and the province of the ad.
- `list_price` (number | null, optional): The struck-through earlier price, when the seller lowered the price.
- `offer_type` (string | null, optional): The site's code for the offer type: buy_now, bidding or classified.
- `description` (string | null, optional)
- `is_available` (boolean | null, optional)
- `category_path` (array, optional)
- `discount_label` (string | null, optional)
- `auction_ends_at` (string | null, optional)
- `delivery_options` (array, optional)
- `price_negotiable` (boolean | null, optional)

## FAQ

### What does "Get Allegro Lokalnie ad" do?

Fetch one ad of Allegro Lokalnie (allegrolokalnie.pl), Allegro's classifieds site, by its link (the url of Search Allegro Lokalnie ads) or its slug (the part after /oferta/). Returns id, name, url, price, list_price (the earlier price when the seller lowered it) and discount_label, currency, images, availability (the stock line, such as "dostępnych 5 szt.", else the first delivery option), condition, offer_type, price_negotiable, delivery_options (each with its price and its price with Allegro Smart), delivery and shipping_price (the first delivery option that is not a pickup), seller (name, type, time on Allegro, last seen), location, badges, params, description, category_path, and the auction end for an auction. rating and review_count are null: an ad shows no product rating. ships_to is null: the site names no delivery place. Prices are in Polish zloty (PLN), text in Polish. Offers of allegro.pl that the search lists link to allegro.pl: use the allegro.pl scripts for them. An ad that does not exist or was removed fails with an error that says so.

### How do I automatically get Allegro Lokalnie ad on allegrolokalnie.pl?

Ask an AI agent connected to Reduck to run reduck/allegrolokalnie.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegrolokalnie.pl/get-product

### Is there a allegrolokalnie.pl API to get Allegro Lokalnie ad?

You do not need one. "Get Allegro Lokalnie ad" drives the real allegrolokalnie.pl pages in a browser, so it works whether or not allegrolokalnie.pl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, badges, coupon, images, params, rating, seller, currency, delivery, location, ships_to, condition, list_price, offer_type, description, availability, is_available, review_count, category_path, discount_label, shipping_price, auction_ends_at, delivery_options, price_negotiable.

### Do I need to be logged in to allegrolokalnie.pl?

No. It only uses pages of allegrolokalnie.pl that are reachable without signing in.

### Does it change anything on allegrolokalnie.pl, or only read data?

It only reads. It looks things up on allegrolokalnie.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allegrolokalnie.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegrolokalnie.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allegrolokalnie.pl/get-product
