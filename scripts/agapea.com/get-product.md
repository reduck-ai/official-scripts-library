# Get Agapea product

Automatically get Agapea product on agapea.com. Read one product page of Agapea (agapea.com), a Spanish bookshop, from its URL or its ISBN: name, authors, publisher, price and the struck-through price before the discount in euros, stock label ("24-48 h", "1 a 7 días", "EN PREVENTA", "Sin existencias"), delivery line with the free-delivery condition, pictures, rating out of 5 with the number of ratings, the latest opinions shown on the page, the details table (pages, language, binding, edition date), the full summary, the categories, and the pack of the collection with its price when the page offers one. A sold-out product has a null price. With zipCode (Spain) or country, the price, the delivery cost and the delivery time are those the checkout gives for that place: abroad, the price can change with the local VAT, and list_price is then null. This puts the product in the browser's empty cart for a moment and takes it out again; if the cart already holds products, the run is refused. Without a place, the page shows no delivery cost for products under 18 €, so shipping_price is null. A product that does not exist fails with a not_found error, and a link that leads to another product is refused. Texts are in Spanish.

- Site: agapea.com
- Address: `reduck/agapea.com/get-product`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agapea.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agapea.com/get-product
```

## Input

- `id` (string, optional): The product's ISBN-13 or article number, as search-products returns it in id, e.g. 9788418173004. Give url or id.
- `url` (string, optional): The product page, as search-products returns it, e.g. https://www.agapea.com/J-K-Rowling/Harry-Potter-y-la-piedra-filosofal-Harry-Potter-1--9788418173004-i.htm. Give url or id.
- `country` (string, optional): ISO 3166 code of the country of delivery, e.g. DE, for its price, delivery cost and time. A country that is not in the shop's list is refused.
- `zipCode` (string, optional): A postcode of Spain, for its delivery cost and time, e.g. 35001. Not with another country than ES.

## Output

- `id` (string, required): ISBN-13, or the shop's article number for a product that is not a book.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, in euros, for the place asked. Null when the product is sold out: the page then shows none.
- `coupon` (string | null, required): What to do to pay less than price. Null: the product page shows no coupon.
- `images` (array, required): Front cover, then back cover when the page has one.
- `rating` (number | null, required): Average rating out of 5, to the half star the page draws. Null when nobody rated it.
- `authors` (array, required)
- `reviews` (array, required): The opinions the page shows first, 5 at most.
- `currency` (string | null, required)
- `delivery` (string | null, required): The arrival day or the delivery time, and what the page says of its cost. For a place asked, the checkout's line. Null when sold out.
- `ships_to` (string | null, required): The place of the delivery: España Peninsular as the page names it, or the place the checkout shows once asked.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The struck-through price before the discount. Null when none, or when the price of the place asked is not the page's.
- `availability` (string | null, required): The page's stock label: 24-48 h, 1 a 7 días, EN PREVENTA, Sin existencias…
- `review_count` (integer | null, required): The number of ratings (valoraciones).
- `shipping_price` (number | null, required): What delivery adds, in euros. 0 when the page says it is free with this product. Null when it is free only above a basket of 18 € and no place is asked.
- `details` (array, optional): The page's details table: publisher, edition date, pages, size, language, ISBN, binding.
- `publisher` (string | null, optional)
- `breadcrumb` (array, optional)
- `collection` (object | null, optional): The pack of the whole collection that the page sells beside the product. Null when none.
- `description` (string | null, optional)
- `free_shipping` (string | null, optional): The page's free-delivery line, with its condition. It holds for peninsular Spain and Portugal, Tenerife, Gran Canaria and Mallorca.
- `opinion_count` (integer | null, optional): The number of written opinions (opiniones).

## FAQ

### What does "Get Agapea product" do?

Read one product page of Agapea (agapea.com), a Spanish bookshop, from its URL or its ISBN: name, authors, publisher, price and the struck-through price before the discount in euros, stock label ("24-48 h", "1 a 7 días", "EN PREVENTA", "Sin existencias"), delivery line with the free-delivery condition, pictures, rating out of 5 with the number of ratings, the latest opinions shown on the page, the details table (pages, language, binding, edition date), the full summary, the categories, and the pack of the collection with its price when the page offers one. A sold-out product has a null price. With zipCode (Spain) or country, the price, the delivery cost and the delivery time are those the checkout gives for that place: abroad, the price can change with the local VAT, and list_price is then null. This puts the product in the browser's empty cart for a moment and takes it out again; if the cart already holds products, the run is refused. Without a place, the page shows no delivery cost for products under 18 €, so shipping_price is null. A product that does not exist fails with a not_found error, and a link that leads to another product is refused. Texts are in Spanish.

### How do I automatically get Agapea product on agapea.com?

Ask an AI agent connected to Reduck to run reduck/agapea.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agapea.com/get-product

### Is there a agapea.com API to get Agapea product?

You do not need one. "Get Agapea product" drives the real agapea.com pages in a browser, so it works whether or not agapea.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country, zipCode.

### What does it return?

It returns id, url, name, price, coupon, images, rating, authors, details, reviews, currency, delivery, ships_to, condition, publisher, breadcrumb, collection, list_price, description, availability, review_count, free_shipping, opinion_count, shipping_price.

### Do I need to be logged in to agapea.com?

No. It only uses pages of agapea.com that are reachable without signing in.

### Does it change anything on agapea.com, or only read data?

It only reads. It looks things up on agapea.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agapea.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agapea.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agapea.com/get-product
