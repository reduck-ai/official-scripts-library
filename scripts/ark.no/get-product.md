# Get ARK product

Automatically get ARK product on ark.no. Get one product of ark.no, the Norwegian bookshop ARK Bokhandel (books, games, toys, stationery), by its id (ISBN or EAN) or the link of its page. Returns name, price in Norwegian kroner, the higher price beside it with its label (Normalpris before a discount, Butikkpris in ARK's stores), the price for ARK-venn members when there is one, pictures, stock in stores and online with the expected dispatch, rating, the 20 newest reviews, description, all product details (format, publisher, pages, size), and the other formats and editions with their prices. price is always what a shopper who is not a member pays. shipping_price is 0 for products marked Fri frakt (free delivery), and null for the others, as the page shows no delivery price. A product that ark.no does not have, or a link that opens another product, fails with an error that says so.

- Site: ark.no
- Address: `reduck/ark.no/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ark.no/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ark.no/get-product
```

## Input

- `id` (string, optional): The product's id: its ISBN or EAN, as Search ARK products gives it, for example 9788202434694. Give id or url.
- `url` (string, optional): The link of the product's page: https://www.ark.no/produkt/… Give id or url.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): What a shopper who is not a member pays online, as the page draws it.
- `coupon` (string | null, required): What a shopper does to pay less than price, in the page's words: the price for ARK-venn members, ARK's free loyalty club, with its label, the saving and the page's prompt to join. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): The online stock line with its dispatch time. Null when the product is sold out online.
- `ships_to` (null, required): Null: the page names no place.
- `condition` (null, required): Null: the page states no condition.
- `list_price` (number | null, required): The higher price drawn beside the price. Null when there is none.
- `availability` (string | null, required): The first stock line of a way to get the product, in the page's words, for example "Tilgjengelig i 47 butikker".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 for a product marked Fri frakt. Null otherwise: the page shows no delivery price.
- `stock` (array, optional): Each stock line of the page: the stores, then online.
- `badges` (array, optional)
- `byline` (string | null, optional): The line under the name: authors, year and series of a book, brand of another product.
- `saving` (string | null, optional): The saving as the page writes it. For a member price, it is the member's saving.
- `formats` (array, optional)
- `reviews` (array | null, optional): The 20 newest. Null when they could not be read.
- `editions` (array, optional): The other editions the page lists.
- `attributes` (object, optional): The rows of the product information, as the page names them.
- `breadcrumb` (array, optional)
- `price_note` (string | null, optional): The line under the price, for example the lowest price of the last 30 days.
- `description` (string | null, optional)
- `member_price` (number | null, optional)
- `list_price_label` (string | null, optional): What the page calls it: "Normalpris:" before a discount, "Butikkpris:" for the price in ARK's stores.
- `rating_breakdown` (object | null, optional): The number of ratings for each number of stars.
- `member_price_label` (string | null, optional)

## FAQ

### What does "Get ARK product" do?

Get one product of ark.no, the Norwegian bookshop ARK Bokhandel (books, games, toys, stationery), by its id (ISBN or EAN) or the link of its page. Returns name, price in Norwegian kroner, the higher price beside it with its label (Normalpris before a discount, Butikkpris in ARK's stores), the price for ARK-venn members when there is one, pictures, stock in stores and online with the expected dispatch, rating, the 20 newest reviews, description, all product details (format, publisher, pages, size), and the other formats and editions with their prices. price is always what a shopper who is not a member pays. shipping_price is 0 for products marked Fri frakt (free delivery), and null for the others, as the page shows no delivery price. A product that ark.no does not have, or a link that opens another product, fails with an error that says so.

### How do I automatically get ARK product on ark.no?

Ask an AI agent connected to Reduck to run reduck/ark.no/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ark.no/get-product

### Is there a ark.no API to get ARK product?

You do not need one. "Get ARK product" drives the real ark.no pages in a browser, so it works whether or not ark.no offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, stock, badges, byline, coupon, images, rating, saving, formats, reviews, currency, delivery, editions, ships_to, condition, attributes, breadcrumb, list_price, price_note, description, availability, member_price, review_count, shipping_price, list_price_label, rating_breakdown, member_price_label.

### Do I need to be logged in to ark.no?

No. It only uses pages of ark.no that are reachable without signing in.

### Does it change anything on ark.no, or only read data?

It only reads. It looks things up on ark.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ark.no/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ark.no/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ark.no/get-product
