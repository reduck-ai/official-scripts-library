# Get Classic Football Shirts product

Automatically get Classic Football Shirts product on classicfootballshirts.com. Read one product of Classic Football Shirts (classicfootballshirts.com, US store) from its URL or its id, as Search Classic Football Shirts products gives them. Returns its name, SKU, brand, condition, price, price before a discount, discount label, pictures, stock line, the sizes offered with their price and stock, delivery date line, delivery price, the shipping rates the page lists by destination, its details (size, defects, features), notes and breadcrumb. A size that is sold out is not offered by the shop, so it is not listed. A product out of stock keeps its page but shows no price: price is then null and availability is \"Out of stock\". shipping_price is the rate the page gives for the United States; it is null for a product above the amount from which the shop says delivery is free, as shipping_rates then tells. The shop shows no rating or reviews of a product, and has no place picker: ships_to is the place its delivery panel names. A product that does not exist, or a link that now leads to another page, is refused with an error that says so.

- Site: classicfootballshirts.com
- Address: `reduck/classicfootballshirts.com/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/classicfootballshirts.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/get-product
```

## Input

- `id` (string, optional): The product's id, a number, from a search. Give url or id.
- `url` (string, optional): The product's URL on www.classicfootballshirts.com. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Null when the product is out of stock: the page then shows no price.
- `coupon` (string | null, required): Null: the page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no rating of a product.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, without its countdown, for example "for delivery from Thursday, 7 January". The date can change with the country the browser is in, which the page does not name.
- `ships_to` (string | null, required): The place the delivery panel of the page is open on, for its rate.
- `condition` (string | null, required): For example "Brand New - With Tags", "Excellent" or "Very Good".
- `list_price` (number | null, required): The struck-through price before the discount. Null when the page strikes none.
- `availability` (string | null, required): The stock line of the page: "In stock" or "Out of stock".
- `review_count` (integer | null, required): Null: the shop shows no reviews of a product.
- `shipping_price` (number | null, required): The rate the page gives for delivery in the United States ("From US$10.99"). Null for a product above the amount from which delivery is free, for one out of stock, and when the prices are in another currency than the rates.
- `sku` (string | null, optional)
- `brand` (string | null, optional): Null on a product out of stock.
- `details` (array, optional)
- `in_stock` (boolean | null, optional): Null when the shop did not give the stock.
- `variants` (array, optional): The choices the page offers, such as sizes. Empty for a one-off item, whose size is in details.
- `breadcrumb` (array, optional)
- `description` (string | null, optional): The notes of the page. Null when it has none.
- `discount_label` (string | null, optional): The discount beside the price, for example "35% off".
- `shipping_rates` (array, optional)

## FAQ

### What does "Get Classic Football Shirts product" do?

Read one product of Classic Football Shirts (classicfootballshirts.com, US store) from its URL or its id, as Search Classic Football Shirts products gives them. Returns its name, SKU, brand, condition, price, price before a discount, discount label, pictures, stock line, the sizes offered with their price and stock, delivery date line, delivery price, the shipping rates the page lists by destination, its details (size, defects, features), notes and breadcrumb. A size that is sold out is not offered by the shop, so it is not listed. A product out of stock keeps its page but shows no price: price is then null and availability is \"Out of stock\". shipping_price is the rate the page gives for the United States; it is null for a product above the amount from which the shop says delivery is free, as shipping_rates then tells. The shop shows no rating or reviews of a product, and has no place picker: ships_to is the place its delivery panel names. A product that does not exist, or a link that now leads to another page, is refused with an error that says so.

### How do I automatically get Classic Football Shirts product on classicfootballshirts.com?

Ask an AI agent connected to Reduck to run reduck/classicfootballshirts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/get-product

### Is there a classicfootballshirts.com API to get Classic Football Shirts product?

You do not need one. "Get Classic Football Shirts product" drives the real classicfootballshirts.com pages in a browser, so it works whether or not classicfootballshirts.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, brand, price, coupon, images, rating, details, currency, delivery, in_stock, ships_to, variants, condition, breadcrumb, list_price, description, availability, review_count, discount_label, shipping_price, shipping_rates.

### Do I need to be logged in to classicfootballshirts.com?

No. It only uses pages of classicfootballshirts.com that are reachable without signing in.

### Does it change anything on classicfootballshirts.com, or only read data?

It only reads. It looks things up on classicfootballshirts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/classicfootballshirts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/classicfootballshirts.com/get-product
