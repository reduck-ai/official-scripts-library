# Get AbeBooks listing

Automatically get AbeBooks listing on abebooks.com. Read one AbeBooks.com listing (one copy offered by one seller) from its id or URL, as search-products returns them. Returns its name, author, publisher, language, ISBN, series, price in US dollars and, when the seller is on sale, the original price and discount, the seller's offer when the page shows one (coupon, for example "Buy 3 items, get 5% off", never taken off price), condition, quantity available, shipping price and line, ships-from line, destination and delivery time for the chosen country (U.S.A. by default), the seller (name, URL, location, rating, seller since), the seller's description and inventory number, the title's Goodreads rating and rating count as the page shows them, the synopsis, the bibliographic details, the new and used offers of the title when the page shows them, and the first pictures of its gallery, main one first. A listing that does not ship to the country says so in delivery, with no shipping price. A sold listing returns with an availability that says it is no longer available while its page is up; once its page is gone, it fails with cause not_found.

- Site: abebooks.com
- Address: `reduck/abebooks.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abebooks.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abebooks.com/get-product
```

## Input

- `id` (string, optional): The listing id, as search-products returns it.
- `url` (string, optional): The listing URL, ending in /<id>/bd. Used when id is not given.
- `country` (string, optional): Shipping destination, as a two-letter country code (US, NL, GB): the shipping price and ships_to are for it. Omit for the U.S.A.
- `ship_to` (string, optional): The same destination as the site's own three-letter code (USA, CAN, GBR). Used when country is not given.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The offer of this listing's seller to pay less than price, in the page's words, for example "Buy 3 items, get 5% off": the items are to be bought from this seller. price never includes it. Null when the page shows none.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): The title's average rating out of 5, from the source the page names (Goodreads). Null when the page shows none.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line of the buy box, for example "US$ 10.79 shipping", or "This item doesn't ship to Netherlands".
- `ships_to` (string | null, required): The destination the shipping line names, for example "U.S.A." or "Netherlands". Null on a sold listing, which shows no shipping.
- `condition` (string | null, required)
- `availability` (string | null, required): The quantity line, for example "Quantity: 8 available", or "This specific item is no longer available." on a sold listing.
- `requested_id` (string, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The shipping price to the destination, 0 when the page says it is free. Null when the listing does not ship there.
- `isbn` (string | null, optional): The ISBN line, for example "ISBN 10 / ISBN 13: 0441013597 / 9780441013593".
- `author` (string | null, optional)
- `seller` (object, optional)
- `series` (string | null, optional)
- `ship_to` (string, optional): The site's code of the destination that was set.
- `discount` (string | null, optional): The seller's sale, already taken off price, for example "50% off".
- `language` (string | null, optional)
- `synopsis` (string | null, optional)
- `image_url` (string | null, optional)
- `publisher` (string | null, optional): The publisher line, for example "Published by Penguin Publishing Group, 2005".
- `attributes` (object, optional): The rows of the bibliographic details, by the site's key (title, author, publisher, publishyear, condition, binding, language, isbn10, isbn13, series, edition...).
- `breadcrumb` (array, optional)
- `image_type` (string | null, optional): "Stock Image" or "Seller Image".
- `list_price` (number | null, optional): The price before the seller's sale, when the page shows one.
- `new_offers` (string | null, optional): For example "New offers (33) from US$ 13.52".
- `price_text` (string | null, optional)
- `ships_from` (string | null, optional): For example "Ships from Germany to U.S.A.". Null when the listing does not ship to the destination.
- `description` (string | null, optional)
- `used_offers` (string | null, optional)
- `delivery_time` (string | null, optional): The delivery time of the first shipping option, for example "10 to 20 business days".
- `rating_source` (string | null, optional)
- `list_price_text` (string | null, optional)
- `seller_inventory` (string | null, optional)

## FAQ

### What does "Get AbeBooks listing" do?

Read one AbeBooks.com listing (one copy offered by one seller) from its id or URL, as search-products returns them. Returns its name, author, publisher, language, ISBN, series, price in US dollars and, when the seller is on sale, the original price and discount, the seller's offer when the page shows one (coupon, for example "Buy 3 items, get 5% off", never taken off price), condition, quantity available, shipping price and line, ships-from line, destination and delivery time for the chosen country (U.S.A. by default), the seller (name, URL, location, rating, seller since), the seller's description and inventory number, the title's Goodreads rating and rating count as the page shows them, the synopsis, the bibliographic details, the new and used offers of the title when the page shows them, and the first pictures of its gallery, main one first. A listing that does not ship to the country says so in delivery, with no shipping price. A sold listing returns with an availability that says it is no longer available while its page is up; once its page is gone, it fails with cause not_found.

### How do I automatically get AbeBooks listing on abebooks.com?

Ask an AI agent connected to Reduck to run reduck/abebooks.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.com/get-product

### Is there a abebooks.com API to get AbeBooks listing?

You do not need one. "Get AbeBooks listing" drives the real abebooks.com pages in a browser, so it works whether or not abebooks.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country, ship_to.

### What does it return?

It returns id, url, isbn, name, price, author, coupon, images, rating, seller, series, ship_to, currency, delivery, discount, language, ships_to, synopsis, condition, image_url, publisher, attributes, breadcrumb, image_type, list_price, new_offers, price_text, ships_from, description, used_offers, availability, requested_id, review_count, delivery_time, rating_source, shipping_price, list_price_text, seller_inventory.

### Do I need to be logged in to abebooks.com?

No. It only uses pages of abebooks.com that are reachable without signing in.

### Does it change anything on abebooks.com, or only read data?

It only reads. It looks things up on abebooks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abebooks.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abebooks.com/get-product
