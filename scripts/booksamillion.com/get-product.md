# Get Books-A-Million product

Automatically get Books-A-Million product on booksamillion.com. Read one Books-A-Million (booksamillion.com) product page from its URL or its ISBN or item id (from Search Books-A-Million products): name, authors, format, price, struck-through retail price and savings label, the offer under the price ("Buy 1, Get 1 50% Off!"), online stock line, the shipping line ("FREE Shipping for Club Members"), picture, description, rating out of 5, rating count, the share of reviewers who recommend it, and the reviews the page shows. Give a US zipCode to set the nearest store: its pickup and same-day delivery stock are then those of that store. Prices are in US dollars.

- Site: booksamillion.com
- Address: `reduck/booksamillion.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/booksamillion.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/get-product
```

## Input

- `id` (string, optional): The ISBN-13 or item id, from Search Books-A-Million products. Used when url is not given.
- `url` (string, optional): The product page URL, for example https://www.booksamillion.com/p/Harry-Potter-Hardcover-Boxed-Set/J-K-Rowling/9781338864281.
- `zipCode` (string, optional): A US zip code, for example 35203. Sets the nearest store within 50 miles as My Store, which adds its pickup and same-day delivery stock. With no store that near, the site keeps its own choice: ships_to says which.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The offer the page shows under the price, with what to do for it ("Buy 1, Get 1 50% Off!"), null when it shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The store the page names as the shopper's ("My Store: Trussville, AL"), null when it names none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives free shipping to club members only and no price for others.
- `format` (string | null, optional)
- `authors` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `discount_note` (string | null, optional): What the page says about discounts on this item ("Item may not be eligible for special discounts or coupons."), null when it says nothing.
- `savings_label` (string | null, optional)
- `recommend_label` (string | null, optional)
- `same_day_delivery` (string | null, optional): The same-day delivery line ("Delivered today if ordered by 3pm."), null when the page offers none.
- `same_day_availability` (string | null, optional): The stock line of same-day delivery from that store, null when the page offers none.
- `store_pickup_availability` (string | null, optional): The stock line of free in-store pickup at the store in ships_to, null when the page names no store.

## FAQ

### What does "Get Books-A-Million product" do?

Read one Books-A-Million (booksamillion.com) product page from its URL or its ISBN or item id (from Search Books-A-Million products): name, authors, format, price, struck-through retail price and savings label, the offer under the price ("Buy 1, Get 1 50% Off!"), online stock line, the shipping line ("FREE Shipping for Club Members"), picture, description, rating out of 5, rating count, the share of reviewers who recommend it, and the reviews the page shows. Give a US zipCode to set the nearest store: its pickup and same-day delivery stock are then those of that store. Prices are in US dollars.

### How do I automatically get Books-A-Million product on booksamillion.com?

Ask an AI agent connected to Reduck to run reduck/booksamillion.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/get-product

### Is there a booksamillion.com API to get Books-A-Million product?

You do not need one. "Get Books-A-Million product" drives the real booksamillion.com pages in a browser, so it works whether or not booksamillion.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, price, coupon, format, images, rating, authors, reviews, currency, delivery, ships_to, condition, list_price, description, availability, review_count, discount_note, savings_label, shipping_price, recommend_label, same_day_delivery, same_day_availability, store_pickup_availability.

### Do I need to be logged in to booksamillion.com?

No. It only uses pages of booksamillion.com that are reachable without signing in.

### Does it change anything on booksamillion.com, or only read data?

It only reads. It looks things up on booksamillion.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/booksamillion.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/booksamillion.com/get-product
