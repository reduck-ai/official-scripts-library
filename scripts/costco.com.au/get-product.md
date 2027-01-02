# Get Costco Australia product

Automatically get Costco Australia product on costco.com.au. Fetch one Costco Australia (costco.com.au) product from its product id (the end of a costco.com.au/.../p/... link, e.g. 259589) or the link itself: name, brand, price in Australian dollars ("Your Price" after a saving), list_price (the Online Price before the saving) with the saving and its dates, coupon (an offer that is not in price, for example "4 tyres for the price of 3"), unit price, availability, delivery line, rating, review count, the first reviews of the page, the pictures of the gallery, features, description, specifications, breadcrumb, the notices of the page (such as a longer delivery time), the options (colour, size) with the product id, stock and price of each, the services sold with it, and the minimum and maximum purchase. A product whose page says "Member Only Item" has a null price and members_only true. Business delivery items have a price only for a postcode: give zipCode (an Australian postcode, for example 3134), which ships_to then names; without it their price is null and needs_postcode is true. The other products have one price and one delivery promise for the whole country. Costco shows no item condition, so condition is always null. An id that does not exist fails with cause "not_found", and a postcode that Costco does not support with cause "invalid_postcode". When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.com.au
- Address: `reduck/costco.com.au/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.com.au/get-product
```

## Input

- `product` (string, required): The product id (the end of a costco.com.au/.../p/... link, e.g. 259589) or the product page link itself.
- `zipCode` (string, optional): An Australian postcode to deliver to (e.g. 3134), set as the site's Set Delivery Postal Code form does.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, after the saving of promo. For a product with options still to choose, the lowest. Null on a member only item, and on a business delivery item without a postcode or outside its area.
- `coupon` (string | null, required): An offer that is not in price, in the page's words, for example "4 tyres for the price of 3. …". Several are separated by " | ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, to one decimal as on the page. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery lines of the page, for example "Price includes delivery. Please allow 2-5 business days for delivery. Regional and remote areas may require additional transit time".
- `ships_to` (string | null, required): The Delivery Postal Code that the page names, on business delivery items. Null on the others, which have one delivery promise for the country, and when no postcode is set.
- `condition` (string | null, required): Null: Costco's pages state no condition.
- `list_price` (number | null, required): The Online Price that the page shows above the saving. Null without a saving.
- `product_id` (string, required)
- `availability` (string | null, required): "Out of Stock" or "Not Available for Business Delivery", else the delivery line of the page. Null when the page shows neither.
- `review_count` (integer | null, required): The count beside the rating, ratings without a text included.
- `shipping_price` (number | null, required): 0 when the page says Price includes delivery. Null when it shows no delivery price.
- `unit` (string | null, optional): The unit of unit_price, for example "per 100 g".
- `brand` (string | null, optional)
- `promo` (string | null, optional): The saving, already in price, for example "Save $130.00".
- `badges` (array, optional): The badges on the picture, for example "Hot Buy".
- `notices` (array, optional): The other notices under the price, in the page's words, such as a delivery time for bulky goods or the areas of business delivery.
- `options` (array, optional): The choices of the page, such as each colour or size. Empty when the product has none.
- `reviews` (array | null, optional): The first reviews of the page, up to 8, in its order. Empty when there are none, null when they did not load.
- `features` (array, optional)
- `services` (array, optional): The services the site's data ties to the product, such as tyre fitting, which the page can leave for the cart. Empty when there are none.
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `promo_ends` (string | null, optional): Last day of the saving (YYYY-MM-DD).
- `unit_price` (number | null, optional)
- `description` (string | null, optional)
- `max_quantity` (integer | null, optional): The most a shopper can buy. Null without a limit.
- `members_only` (boolean, optional): The site shows the price to signed-in members only.
- `min_quantity` (integer | null, optional): The least a shopper must buy. Null when it is one.
- `promo_starts` (string | null, optional): First day of the saving (YYYY-MM-DD).
- `needs_postcode` (boolean, optional): The page says Shipping Restrictions and asks for a postcode to show the price.
- `specifications` (array, optional)
- `stock_quantity` (integer | null, optional): The stock count in the page's data, which the page does not draw. Null when it gives none.
- `business_delivery` (boolean, optional): Sold for business delivery, in the areas around some warehouses.

## FAQ

### What does "Get Costco Australia product" do?

Fetch one Costco Australia (costco.com.au) product from its product id (the end of a costco.com.au/.../p/... link, e.g. 259589) or the link itself: name, brand, price in Australian dollars ("Your Price" after a saving), list_price (the Online Price before the saving) with the saving and its dates, coupon (an offer that is not in price, for example "4 tyres for the price of 3"), unit price, availability, delivery line, rating, review count, the first reviews of the page, the pictures of the gallery, features, description, specifications, breadcrumb, the notices of the page (such as a longer delivery time), the options (colour, size) with the product id, stock and price of each, the services sold with it, and the minimum and maximum purchase. A product whose page says "Member Only Item" has a null price and members_only true. Business delivery items have a price only for a postcode: give zipCode (an Australian postcode, for example 3134), which ships_to then names; without it their price is null and needs_postcode is true. The other products have one price and one delivery promise for the whole country. Costco shows no item condition, so condition is always null. An id that does not exist fails with cause "not_found", and a postcode that Costco does not support with cause "invalid_postcode". When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically get Costco Australia product on costco.com.au?

Ask an AI agent connected to Reduck to run reduck/costco.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com.au/get-product

### Is there a costco.com.au API to get Costco Australia product?

You do not need one. "Get Costco Australia product" drives the real costco.com.au pages in a browser, so it works whether or not costco.com.au offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, unit, brand, price, promo, badges, coupon, images, rating, notices, options, reviews, currency, delivery, features, services, ships_to, condition, breadcrumb, list_price, price_text, product_id, promo_ends, unit_price, description, availability, max_quantity, members_only, min_quantity, promo_starts, review_count, needs_postcode, shipping_price, specifications, stock_quantity, business_delivery.

### Do I need to be logged in to costco.com.au?

No. It only uses pages of costco.com.au that are reachable without signing in.

### Does it change anything on costco.com.au, or only read data?

It only reads. It looks things up on costco.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.com.au/get-product
