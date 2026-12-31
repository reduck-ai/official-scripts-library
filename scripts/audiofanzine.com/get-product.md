# Get Audiofanzine ad

Automatically get Audiofanzine ad on audiofanzine.com. Read one classified ad of Audiofanzine (fr.audiofanzine.com, France, used music gear and shops' B-stock) from its link or id, as one object: title, price in euros and the price before the seller lowered it, price with the site's buyer protection, condition, photos, full description, the ad's labels (complete, with invoice, accepts exchanges), its details (brand, model, category, date), delivery line, the seller with place, reply time, rating and the reviews the page shows, and the models the ad is about with their user rating, used value and lowest new price. An ad has no product reviews: rating and review_count are the seller's. A wanted ad often shows no price. The site shows no delivery price and takes no delivery place. An ad that was removed, or that does not exist, is refused with an error that says so.

- Site: audiofanzine.com
- Address: `reduck/audiofanzine.com/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audiofanzine.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/get-product
```

## Input

- `product` (string, required): The ad's link or its numeric id, as Search Audiofanzine ads returns them (url or id).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): As the page's heading writes it.
- `price` (number | null, required): The price the seller asks, without the site's optional buyer protection. Null when the ad shows none (a wanted ad).
- `images` (array, required): The photos of the ad, main one first. Empty when it has none.
- `seller` (object, required)
- `attributes` (array, required)
- `related_products` (array, required): The models of the site's catalogue that the ad is about.
- `coupon` (string | null, optional): Always null: the ads show none.
- `labels` (array, optional): In the page's words, for example "Complet", "Avec facture", "Accepte les échanges".
- `rating` (number | null, optional): The seller's average rating out of 5: an ad has no product reviews. Null when no one rated the seller.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): For example "Livraison possible". Null when the item is only handed over in person.
- `ships_to` (string | null, optional): Always null: the page names no place for its delivery line.
- `shop_url` (string | null, optional): For an ad of a partner shop: the link that opens the item on the shop's own site. Null otherwise.
- `condition` (string | null, optional): For example "Occasion · Très bon état".
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price, before the seller lowered it. Null when there is none.
- `price_drop` (string | null, optional): In the site's words, for example "Baisse de prix de 22 %".
- `description` (string | null, optional)
- `availability` (string | null, optional): The ad's delivery or pickup line, for example "Livraison possible" or "Remise en main propre uniquement".
- `installments` (string | null, optional)
- `published_at` (string | null, optional)
- `review_count` (integer | null, optional)
- `secure_price` (number | null, optional): What the buyer pays with the site's secure transaction, delivery not counted. Null when the ad gives no amount.
- `secure_payment` (string | null, optional): In the page's words. Null when the ad does not offer it.
- `shipping_price` (number | null, optional): Always null: the site shows no delivery price.

## FAQ

### What does "Get Audiofanzine ad" do?

Read one classified ad of Audiofanzine (fr.audiofanzine.com, France, used music gear and shops' B-stock) from its link or id, as one object: title, price in euros and the price before the seller lowered it, price with the site's buyer protection, condition, photos, full description, the ad's labels (complete, with invoice, accepts exchanges), its details (brand, model, category, date), delivery line, the seller with place, reply time, rating and the reviews the page shows, and the models the ad is about with their user rating, used value and lowest new price. An ad has no product reviews: rating and review_count are the seller's. A wanted ad often shows no price. The site shows no delivery price and takes no delivery place. An ad that was removed, or that does not exist, is refused with an error that says so.

### How do I automatically get Audiofanzine ad on audiofanzine.com?

Ask an AI agent connected to Reduck to run reduck/audiofanzine.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/get-product

### Is there a audiofanzine.com API to get Audiofanzine ad?

You do not need one. "Get Audiofanzine ad" drives the real audiofanzine.com pages in a browser, so it works whether or not audiofanzine.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, price, coupon, images, labels, rating, seller, currency, delivery, ships_to, shop_url, condition, attributes, breadcrumb, list_price, price_drop, description, availability, installments, published_at, review_count, secure_price, secure_payment, shipping_price, related_products.

### Do I need to be logged in to audiofanzine.com?

No. It only uses pages of audiofanzine.com that are reachable without signing in.

### Does it change anything on audiofanzine.com, or only read data?

It only reads. It looks things up on audiofanzine.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audiofanzine.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audiofanzine.com/get-product
