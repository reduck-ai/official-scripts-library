# Get Barnes & Noble product

Automatically get Barnes & Noble product on barnesandnoble.com. Get one Barnes & Noble (barnesandnoble.com, US) product from its URL or its EAN: title, contributors with their role, format, publisher, imprint, publication date, pages, language, price and price before the discount (null when the page shows none), currency, the badge of the image (for example "50% Off"), availability, description, images, the promotions the site attaches to it, the other formats of the same work with their EAN and price, and its reviews: the average rating, the review count, the count for each star rating and the reviews the page shows first (up to 8). An unknown product is refused.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/get-product`
- Updated: 2026-12-09 (v1)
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
- `badge` (string | null, optional): The badge on the product image, for example 50% Off.
- `pages` (number | null, optional)
- `price` (number | null, optional)
- `title` (string | null, optional)
- `format` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): The average rating, from 1 to 5, or null when the product has no review.
- `edition` (string | null, optional)
- `formats` (array, optional): The formats of the same work the page links to (hardcover, paperback, eBook...).
- `imprint` (string | null, optional)
- `work_id` (string | null, optional): The id in the product URL, shared by the formats of one work.
- `currency` (string | null, optional)
- `language` (string | null, optional)
- `available` (boolean | null, optional)
- `image_url` (string | null, optional)
- `publisher` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price, or null when the page shows none.
- `promotions` (array, optional): The promotions the site attaches to the product, by name.
- `description` (string | null, optional)
- `contributors` (array, optional)
- `publication_date` (string | null, optional)
- `rating_distribution` (object | null, optional): The number of reviews for each star rating, keyed 1 to 5. Null when the product has no review.

## FAQ

### What does "Get Barnes & Noble product" do?

Get one Barnes & Noble (barnesandnoble.com, US) product from its URL or its EAN: title, contributors with their role, format, publisher, imprint, publication date, pages, language, price and price before the discount (null when the page shows none), currency, the badge of the image (for example "50% Off"), availability, description, images, the promotions the site attaches to it, the other formats of the same work with their EAN and price, and its reviews: the average rating, the review count, the count for each star rating and the reviews the page shows first (up to 8). An unknown product is refused.

### How do I automatically get Barnes & Noble product on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product

### Is there a barnesandnoble.com API to get Barnes & Noble product?

You do not need one. "Get Barnes & Noble product" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Optional: ean, url.

### What does it return?

It returns ean, url, badge, pages, price, title, format, images, rating, edition, formats, imprint, reviews, work_id, currency, language, available, image_url, publisher, list_price, promotions, description, contributors, review_count, publication_date, rating_distribution.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It only reads. It looks things up on barnesandnoble.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/get-product
