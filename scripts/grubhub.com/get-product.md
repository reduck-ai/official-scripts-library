# Get Grubhub restaurant and menu

Automatically get Grubhub restaurant and menu on grubhub.com. Read one Grubhub restaurant or store page for delivery to a US ZIP code or address, from its link or its id: name, picture, rating and rating count, delivery time, delivery fee, service fee, order minimum, address, phone, cuisines, price range, delivery hours, offers with their terms, its latest reviews, and its menu by section, each dish with its price, description and picture. A store has no single price, so price is null: each dish has its own, in menu_currency, and a + in its price_text means that a required choice can add to it. A big store (a convenience store, a pharmacy) gives only the first items of its long sections: pass a section's section_id, with its next_page as menu_page, to read more of it. availability is the delivery time, Closed, or Out of range when the store does not deliver to that place; the delivery fee is then null. ships_to is the delivery place as the page names it. Without zipCode or address, it reads the page for New York 10001. A link to no store fails with cause not_found.

- Site: grubhub.com
- Address: `reduck/grubhub.com/get-product`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/grubhub.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/grubhub.com/get-product
```

## Input

- `url` (string, required): The store's link, as Search Grubhub restaurants returns it (https://www.grubhub.com/restaurant/<name>/<id>), or its id.
- `address` (string, optional): A full US address to deliver to (350 5th Ave, New York, NY 10118). Not used when zipCode is given.
- `zipCode` (string, optional): The US ZIP code to deliver to (94103). Default: 10001, New York.
- `menu_page` (integer, optional): The page of that section, from its next_page. Used with section_id only.
- `section_id` (string, optional): Return this section of the menu only, by its section_id from menu.

## Output

- `id` (string, required)
- `url` (string, required)
- `menu` (array, required)
- `name` (string, required)
- `price` (null, required): Null: a store has no single price; each dish has its own.
- `images` (array, required): The store's photo, or its logo when it has none.
- `rating` (number | null, required)
- `currency` (null, required): Null, as price is. See menu_currency.
- `delivery` (string | null, required)
- `ships_to` (string, required): The delivery place as the page names it.
- `condition` (null, required)
- `availability` (string | null, required): "20 min", Closed, or Out of range.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `hours` (array, optional)
- `phone` (string | null, optional)
- `offers` (array | null, optional)
- `address` (string | null, optional)
- `is_open` (boolean | null, optional)
- `reviews` (array | null, optional): The latest written reviews, up to 35. Null when this run could not read them.
- `cuisines` (array, optional)
- `pickup_time` (string | null, optional)
- `price_range` (string | null, optional)
- `service_fee` (string | null, optional): As the page writes it ("10% service fee (max $9)").
- `grubhub_plus` (boolean | null, optional)
- `preorder_for` (string | null, optional): The first time a preorder can be delivered.
- `menu_currency` (string | null, optional)
- `order_minimum` (number | null, optional)
- `distance_miles` (number | null, optional)
- `written_review_count` (integer | null, optional)

## FAQ

### What does "Get Grubhub restaurant and menu" do?

Read one Grubhub restaurant or store page for delivery to a US ZIP code or address, from its link or its id: name, picture, rating and rating count, delivery time, delivery fee, service fee, order minimum, address, phone, cuisines, price range, delivery hours, offers with their terms, its latest reviews, and its menu by section, each dish with its price, description and picture. A store has no single price, so price is null: each dish has its own, in menu_currency, and a + in its price_text means that a required choice can add to it. A big store (a convenience store, a pharmacy) gives only the first items of its long sections: pass a section's section_id, with its next_page as menu_page, to read more of it. availability is the delivery time, Closed, or Out of range when the store does not deliver to that place; the delivery fee is then null. ships_to is the delivery place as the page names it. Without zipCode or address, it reads the page for New York 10001. A link to no store fails with cause not_found.

### How do I automatically get Grubhub restaurant and menu on grubhub.com?

Ask an AI agent connected to Reduck to run reduck/grubhub.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grubhub.com/get-product

### Is there a grubhub.com API to get Grubhub restaurant and menu?

You do not need one. "Get Grubhub restaurant and menu" drives the real grubhub.com pages in a browser, so it works whether or not grubhub.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: address, zipCode, menu_page, section_id.

### What does it return?

It returns id, url, menu, name, hours, phone, price, images, offers, rating, address, is_open, reviews, cuisines, currency, delivery, ships_to, condition, pickup_time, price_range, service_fee, availability, grubhub_plus, preorder_for, review_count, menu_currency, order_minimum, distance_miles, shipping_price, written_review_count.

### Do I need to be logged in to grubhub.com?

No. It only uses pages of grubhub.com that are reachable without signing in.

### Does it change anything on grubhub.com, or only read data?

It only reads. It looks things up on grubhub.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/grubhub.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grubhub.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/grubhub.com/get-product
