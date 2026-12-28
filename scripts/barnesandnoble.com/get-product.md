# Get Barnes & Noble product

Automatically get Barnes & Noble product on barnesandnoble.com. Get one Barnes & Noble (barnesandnoble.com, US) product from its URL or its EAN: name, contributors with their role, format, publisher, imprint, publication date, pages, language, price and price before the discount (null when the page shows none), the coupon (an offer to meet, such as Buy One, Get One 50% Off, and the member discount), the membership line, currency, the badge of the image (for example "50% Off"), availability (the stock line, such as In stock or a release date), the delivery lines with the free-shipping condition, the shipping price when the page gives one without a condition, description, images, promotions, the other formats of the same work with their EAN and price, and its reviews: the average rating, the review count, the count for each star rating and the reviews the page shows first (up to 8). An unknown product is refused.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/get-product`
- Updated: 2026-12-27 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barnesandnoble.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product
```

## Input

- `ean` (string, optional): The product's 13-digit EAN (ISBN-13 for a book). Used when url is not given.
- `url` (string, optional): A Barnes & Noble product URL (https://www.barnesandnoble.com/w/...), as list_deals and search-products return it.

## Output

- `ean` (string, required)
- `url` (string, required)
- `reviews` (array, required): The reviews the product page shows first (up to 8). get-product-reviews returns them all.
- `review_count` (number, required)
- `name` (string | null, optional)
- `badge` (string | null, optional): The badge on the product image, for example 50% Off.
- `pages` (number | null, optional)
- `price` (number | null, optional): The price without the coupon.
- `title` (string | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than price, and what it saves, in the page's words: an offer to meet (Buy One, Get One 50% Off) or the member discount (Premium Members save an extra 10%...). Several are separated by " | ". Null when the page shows none: a markdown already in the price is not one.
- `format` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): The average rating, from 1 to 5, or null when the product has no review.
- `edition` (string | null, optional)
- `formats` (array, optional): The formats of the same work the page links to (hardcover, paperback, eBook...).
- `imprint` (string | null, optional)
- `work_id` (string | null, optional): The id in the product URL, shared by the formats of one work.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The shipping lines of the buy box, for example Ships in 1-2 days. Free standard shipping on orders over $60.
- `language` (string | null, optional)
- `ships_to` (null, optional): Always null: the page names no place for its delivery line, which holds for the whole United States.
- `available` (boolean | null, optional)
- `condition` (null, optional): Always null: the page shows no condition (the shop sells new items).
- `image_url` (string | null, optional)
- `publisher` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price, or null when the page shows none.
- `membership` (string | null, optional): What members get on this product, as the page says it. Some products only collect stamps, with no member discount.
- `promotions` (array, optional): The promotions the site attaches to the product, by name.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the buy box, for example In stock. Null when the page shows none.
- `contributors` (array, optional)
- `shipping_price` (number | null, optional): 0 when the page says shipping is free with no condition; null when it shows no price or one that depends on the basket (free on orders over $60).
- `publication_date` (string | null, optional)
- `rating_distribution` (object | null, optional): The number of reviews for each star rating, keyed 1 to 5. Null when the product has no review.

## FAQ

### What does "Get Barnes & Noble product" do?

Get one Barnes & Noble (barnesandnoble.com, US) product from its URL or its EAN: name, contributors with their role, format, publisher, imprint, publication date, pages, language, price and price before the discount (null when the page shows none), the coupon (an offer to meet, such as Buy One, Get One 50% Off, and the member discount), the membership line, currency, the badge of the image (for example "50% Off"), availability (the stock line, such as In stock or a release date), the delivery lines with the free-shipping condition, the shipping price when the page gives one without a condition, description, images, promotions, the other formats of the same work with their EAN and price, and its reviews: the average rating, the review count, the count for each star rating and the reviews the page shows first (up to 8). An unknown product is refused.

### How do I automatically get Barnes & Noble product on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product

### Is there a barnesandnoble.com API to get Barnes & Noble product?

You do not need one. "Get Barnes & Noble product" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Optional: ean, url.

### What does it return?

It returns ean, url, name, badge, pages, price, title, coupon, format, images, rating, edition, formats, imprint, reviews, work_id, currency, delivery, language, ships_to, available, condition, image_url, publisher, list_price, membership, promotions, description, availability, contributors, review_count, shipping_price, publication_date, rating_distribution.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It only reads. It looks things up on barnesandnoble.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/get-product
