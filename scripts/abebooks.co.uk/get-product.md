# Get AbeBooks UK listing

Automatically get AbeBooks UK listing on abebooks.co.uk. Read one AbeBooks.co.uk listing (one copy offered by one seller) from its id or URL, as search-products returns them. Returns its name, author, publisher, language, ISBN, series, price in pounds sterling and, when the seller is on sale, the original price and discount, the seller's offer when the page shows one (coupon, never taken off price), condition, quantity available, shipping price and line, ships-from line, destination and delivery time for the chosen country (United Kingdom by default), the seller (name, URL, location, rating, seller since), the seller's description and inventory number, the title's Goodreads rating and rating count as the page shows them, the synopsis, the bibliographic details, the new and used offers of the title when the page shows them, and the first pictures of its gallery, main one first. A listing that does not ship to the country says so in delivery, with no shipping price. A sold listing returns with an availability that says it is no longer available while its page is up; once its page is gone, it fails with cause not_found.

- Site: abebooks.co.uk
- Address: `reduck/abebooks.co.uk/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abebooks.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/get-product
```

## Input

- `id` (string, optional): The listing id, as search-products returns it.
- `url` (string, optional): The listing URL, ending in /<id>/bd. Used when id is not given.
- `country` (string, optional): Shipping destination, as a two-letter country code (GB, IE, US): the shipping price and ships_to are for it. Omit for the United Kingdom.
- `ship_to` (string, optional): The same destination as the site's own three-letter code (GBR, IRL, USA). Used when country is not given.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The offer of this listing's seller to pay less than price, in the page's words, for example "Buy 3 items, get 5% off": the items are to be bought from this seller. price never includes it. Null when the page shows none.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): The title's average rating out of 5, from the source the page names (Goodreads). Null when the page shows none.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line of the buy box, for example "£ 2.19 shipping", or a line that says the item does not ship to the destination.
- `ships_to` (string | null, required): The destination the shipping line names, for example "United Kingdom" or "Ireland". Null on a sold listing, which shows no shipping.
- `condition` (string | null, required)
- `list_price` (number | null, required): The price before the seller's sale, when the page shows one.
- `availability` (string | null, required): The quantity line, for example "Quantity: 1 available", or a line that says the item is no longer available on a sold listing.
- `requested_id` (string, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The shipping price to the destination, 0 when the page says it is free. Null when the listing does not ship there.
- `isbn` (string | null, optional): The ISBN line, for example "ISBN 10 / ISBN 13: 2218053233 / 9782218053238".
- `author` (string | null, optional)
- `seller` (object, optional)
- `series` (string | null, optional)
- `ship_to` (string, optional): The site's code of the destination that was set.
- `discount` (string | null, optional): The seller's sale, already taken off price, for example "50% off".
- `language` (string | null, optional)
- `synopsis` (string | null, optional)
- `image_url` (string | null, optional)
- `publisher` (string | null, optional): The publisher line, for example "Published by Editions Hatier, 1992".
- `attributes` (object, optional): The rows of the bibliographic details, by the site's key (title, author, publisher, publishyear, condition, binding, language, isbn10, isbn13, series, edition...).
- `breadcrumb` (array, optional)
- `image_type` (string | null, optional): "Stock Image" or "Seller Image".
- `new_offers` (string | null, optional): For example "New offers (33) from £ 9.52".
- `price_text` (string | null, optional)
- `ships_from` (string | null, optional): For example "Ships within United Kingdom". Null when the listing does not ship to the destination.
- `description` (string | null, optional)
- `used_offers` (string | null, optional)
- `delivery_time` (string | null, optional): The delivery time of the first shipping option, for example "2 to 3 business days".
- `rating_source` (string | null, optional)
- `list_price_text` (string | null, optional)
- `seller_inventory` (string | null, optional)

## FAQ

### What does "Get AbeBooks UK listing" do?

Read one AbeBooks.co.uk listing (one copy offered by one seller) from its id or URL, as search-products returns them. Returns its name, author, publisher, language, ISBN, series, price in pounds sterling and, when the seller is on sale, the original price and discount, the seller's offer when the page shows one (coupon, never taken off price), condition, quantity available, shipping price and line, ships-from line, destination and delivery time for the chosen country (United Kingdom by default), the seller (name, URL, location, rating, seller since), the seller's description and inventory number, the title's Goodreads rating and rating count as the page shows them, the synopsis, the bibliographic details, the new and used offers of the title when the page shows them, and the first pictures of its gallery, main one first. A listing that does not ship to the country says so in delivery, with no shipping price. A sold listing returns with an availability that says it is no longer available while its page is up; once its page is gone, it fails with cause not_found.

### How do I automatically get AbeBooks UK listing on abebooks.co.uk?

Ask an AI agent connected to Reduck to run reduck/abebooks.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/get-product

### Is there a abebooks.co.uk API to get AbeBooks UK listing?

You do not need one. "Get AbeBooks UK listing" drives the real abebooks.co.uk pages in a browser, so it works whether or not abebooks.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url, country, ship_to.

### What does it return?

It returns id, url, isbn, name, price, author, coupon, images, rating, seller, series, ship_to, currency, delivery, discount, language, ships_to, synopsis, condition, image_url, publisher, attributes, breadcrumb, image_type, list_price, new_offers, price_text, ships_from, description, used_offers, availability, requested_id, review_count, delivery_time, rating_source, shipping_price, list_price_text, seller_inventory.

### Do I need to be logged in to abebooks.co.uk?

No. It only uses pages of abebooks.co.uk that are reachable without signing in.

### Does it change anything on abebooks.co.uk, or only read data?

It only reads. It looks things up on abebooks.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abebooks.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abebooks.co.uk/get-product
