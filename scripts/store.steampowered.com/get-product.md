# Get Steam store product

Automatically get Steam store product on store.steampowered.com. Read one Steam store app page from its URL or app id: name, price and price before the discount of the item's own edition (numbers and as shown), discount label and promotion line, currency, pictures (header then screenshots), short description, release date, developers, publishers, tags, features, the review summaries the page shows (recent and all reviews, as Steam writes them) with the percent of positive reviews as rating out of 100 and the review count, the coming-soon line when it is not released, and every offer of the page (editions and bundles) with its price. A free-to-play item has price 0; an unreleased one has price null. Mature games open without the age check. An app id with no store page fails with cause "not_found", and one that Steam sends to another app fails with cause "redirected" and names that app. When Steam refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: store.steampowered.com
- Address: `reduck/store.steampowered.com/get-product`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/store.steampowered.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/get-product
```

## Input

- `url` (string, optional): The app's store URL, as Search Steam store products gives it: https://store.steampowered.com/app/<id>/<name>/
- `appid` (string, optional): The app id, instead of url.

## Output

- `url` (string, required)
- `name` (string, required)
- `appid` (string, required)
- `price` (number | null, required): Price of the item's own first edition, 0 when free, null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Percent of positive reviews, on a scale of 100.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `condition` (string | null, required): Null: Steam sells new downloads and states no condition.
- `availability` (string | null, required): The coming-soon line of an unreleased item; null for an item on sale (Steam shows no stock line for a download).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Steam sells downloads and shows no delivery price.
- `tags` (array, optional)
- `offers` (array, optional)
- `promotion` (string | null, optional): The promotion line above the price, for example "SPECIAL PROMOTION! Offer ends in 40:26:48".
- `categories` (array, optional)
- `developers` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `publishers` (array, optional)
- `rating_max` (number | null, optional)
- `description` (string | null, optional)
- `release_date` (string | null, optional)
- `discount_label` (string | null, optional)
- `review_summary` (string | null, optional)
- `list_price_text` (string | null, optional)
- `reviews_summary` (array, optional)

## FAQ

### What does "Get Steam store product" do?

Read one Steam store app page from its URL or app id: name, price and price before the discount of the item's own edition (numbers and as shown), discount label and promotion line, currency, pictures (header then screenshots), short description, release date, developers, publishers, tags, features, the review summaries the page shows (recent and all reviews, as Steam writes them) with the percent of positive reviews as rating out of 100 and the review count, the coming-soon line when it is not released, and every offer of the page (editions and bundles) with its price. A free-to-play item has price 0; an unreleased one has price null. Mature games open without the age check. An app id with no store page fails with cause "not_found", and one that Steam sends to another app fails with cause "redirected" and names that app. When Steam refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Steam store product on store.steampowered.com?

Ask an AI agent connected to Reduck to run reduck/store.steampowered.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/get-product

### Is there a store.steampowered.com API to get Steam store product?

You do not need one. "Get Steam store product" drives the real store.steampowered.com pages in a browser, so it works whether or not store.steampowered.com offers an API for this.

### What information do I need to provide?

Optional: url, appid.

### What does it return?

It returns url, name, tags, appid, price, images, offers, rating, currency, delivery, condition, promotion, categories, developers, list_price, price_text, publishers, rating_max, description, availability, release_date, review_count, discount_label, review_summary, shipping_price, list_price_text, reviews_summary.

### Do I need to be logged in to store.steampowered.com?

No. It only uses pages of store.steampowered.com that are reachable without signing in.

### Does it change anything on store.steampowered.com, or only read data?

It only reads. It looks things up on store.steampowered.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/store.steampowered.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/store.steampowered.com/get-product
