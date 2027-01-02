# Get a Country Door product

Automatically get a Country Door product on countrydoor.com. Read one product of countrydoor.com from its URL or its item number: name, price (the first price of its range when its options cost more or less), price before the sale, the sale's saving line, the monthly credit line, pictures, options (size, color) with what is sold out, rating and review count. A product set (a quilt and its shams) returns the set's price range and each item of the set with its own price. Country Door shows no stock or delivery line on a product page: those fields are null. Prices are in US dollars.

- Site: countrydoor.com
- Address: `reduck/countrydoor.com/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/countrydoor.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/get-product
```

## Input

- `id` (string, optional): The item number (for example N6335911), used when url is not given.
- `url` (string, optional): The product's page on countrydoor.com, as search-products returns it.

## Output

- `id` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The first price the page shows: the lowest of a range.
- `currency` (string | null, required)
- `badges` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional): The saving line, for example "Save up to 18%".
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `set_items` (array, optional)
- `list_price` (number | null, optional): The first struck-through price, null when none.
- `price_text` (string | null, optional)
- `variations` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)
- `monthly_payment` (string | null, optional): The line of Country Door Credit, for example "Only $20.00 a Month".

## FAQ

### What does "Get a Country Door product" do?

Read one product of countrydoor.com from its URL or its item number: name, price (the first price of its range when its options cost more or less), price before the sale, the sale's saving line, the monthly credit line, pictures, options (size, color) with what is sold out, rating and review count. A product set (a quilt and its shams) returns the set's price range and each item of the set with its own price. Country Door shows no stock or delivery line on a product page: those fields are null. Prices are in US dollars.

### How do I automatically get a Country Door product on countrydoor.com?

Ask an AI agent connected to Reduck to run reduck/countrydoor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/get-product

### Is there a countrydoor.com API to get a Country Door product?

You do not need one. "Get a Country Door product" drives the real countrydoor.com pages in a browser, so it works whether or not countrydoor.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, badges, coupon, images, rating, currency, delivery, discount, ships_to, condition, set_items, list_price, price_text, variations, availability, review_count, shipping_price, list_price_text, monthly_payment.

### Do I need to be logged in to countrydoor.com?

No. It only uses pages of countrydoor.com that are reachable without signing in.

### Does it change anything on countrydoor.com, or only read data?

It only reads. It looks things up on countrydoor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/countrydoor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/countrydoor.com/get-product
