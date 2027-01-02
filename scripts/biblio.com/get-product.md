# Get a Biblio book listing

Automatically get a Biblio book listing on biblio.com. Read one Biblio listing (one copy of a book offered by one bookseller) from its URL or its listing id: title, author, edition and year, price and struck-through price when discounted, shipping price and delivery time to the country Biblio detects from the browser's address, condition, description, binding, publisher, date, ISBN, quantity, seller with its location and Top Seller badge, and pictures. Biblio shows no product rating or reviews. Prices are in the currency the site shows (US dollars by default). A listing that no longer exists fails with an error that says so.

- Site: biblio.com
- Address: `reduck/biblio.com/get-product`
- Updated: 2027-01-02 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biblio.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biblio.com/get-product
```

## Input

- `id` (string, optional): The listing id (the number after /d/ in its URL), as search-products returns it.
- `url` (string, optional): The listing's URL, as https://www.biblio.com/book/<slug>/d/<id>.
- `country` (string, optional): The ship-to country, as a country code (NZ, GB), from Biblio's ship-to list. Shipping price and delivery are for it. Default: the country Biblio detects from the browser's address.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `tags` (array, optional)
- `author` (string | null, optional)
- `coupon` (string | null, optional)
- `rating` (number | null, optional): The book's average rating as the page shows it beside its stars ("3.63 / 5"). Null when it shows none.
- `seller` (string | null, optional)
- `details` (object, optional): The DETAILS list, label to value (Binding, Publisher, Date, ISBN, Pages…).
- `savings` (string | null, optional)
- `delivery` (string | null, optional): The shipping lines, as "US$28.21 Shipping to NZL. Standard delivery: 8 to 17 days".
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional): The "was" price of a copy on sale.
- `price_text` (string | null, optional)
- `rating_max` (number | null, optional): Set only when the scale is not 5.
- `sale_label` (string | null, optional): The badge above a discounted price, as the page writes it ("On sale").
- `seller_url` (string | null, optional)
- `top_seller` (boolean, optional)
- `description` (string | null, optional)
- `seller_line` (string | null, optional): As "Ships from Arundel Books of Seattle".
- `availability` (string | null, optional): The quantity line, as "Quantity Available: 1".
- `edition_line` (string | null, optional): The line beside the title, as "Trade paperback - 1990".
- `review_count` (integer | null, optional): The "total reviews" count beside the rating.
- `shipping_price` (number | null, optional)
- `seller_location` (string | null, optional)
- `quantity_available` (integer | null, optional)

## FAQ

### What does "Get a Biblio book listing" do?

Read one Biblio listing (one copy of a book offered by one bookseller) from its URL or its listing id: title, author, edition and year, price and struck-through price when discounted, shipping price and delivery time to the country Biblio detects from the browser's address, condition, description, binding, publisher, date, ISBN, quantity, seller with its location and Top Seller badge, and pictures. Biblio shows no product rating or reviews. Prices are in the currency the site shows (US dollars by default). A listing that no longer exists fails with an error that says so.

### How do I automatically get a Biblio book listing on biblio.com?

Ask an AI agent connected to Reduck to run reduck/biblio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biblio.com/get-product

### Is there a biblio.com API to get a Biblio book listing?

You do not need one. "Get a Biblio book listing" drives the real biblio.com pages in a browser, so it works whether or not biblio.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, tags, price, author, coupon, images, rating, seller, details, savings, currency, delivery, ships_to, condition, list_price, price_text, rating_max, sale_label, seller_url, top_seller, description, seller_line, availability, edition_line, review_count, shipping_price, seller_location, quantity_available.

### Do I need to be logged in to biblio.com?

No. It only uses pages of biblio.com that are reachable without signing in.

### Does it change anything on biblio.com, or only read data?

It only reads. It looks things up on biblio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biblio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biblio.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biblio.com/get-product
