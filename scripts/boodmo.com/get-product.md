# Get boodmo car part

Automatically get boodmo car part on boodmo.com. Fetch one car part from boodmo.com, the Indian marketplace for car spare parts, by its page URL or its id. Returns name, brand, part number (boodmo masks its middle), origin (OEM or Aftermarket), price in rupees and the struck-through MRP, discount, pictures, stock line, delivery line, badges, seller and its rating, every seller's offer, attributes, description and the car models it fits. zipCode sets an Indian pincode to deliver to: the delivery time, and the offer boodmo puts first, are then for that place, which ships_to names. Without it, the page gives only the time to dispatch. shipping_price is 0 when the page says delivery is free, and null when it is not, as the page then shows no amount; delivery_charge gives the amount the site holds for it. boodmo shows no customer reviews of parts, so rating and review_count are null. A part with no seller returns a null price and the page's words in availability. An unknown id fails with an error that says so.

- Site: boodmo.com
- Address: `reduck/boodmo.com/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boodmo.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boodmo.com/get-product
```

## Input

- `id` (string, optional): The part's id: the number that ends its page's address, for example 36647676.
- `url` (string, optional): The part's page, as search-products gives it, for example https://boodmo.com/catalog/part-2630002752-36647676/. Give url or id.
- `zipCode` (string, optional): An Indian pincode to deliver to, for example 560001. Without it the page names no place.

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required): In rupees, all taxes included, for the offer the page puts first. Null when nobody sells it now.
- `coupon` (string | null, required): Null: the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: boodmo rates sellers, not parts.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, in the page's words.
- `ships_to` (string | null, required): The place the page names after Deliver to. Null when no pincode is set.
- `condition` (string | null, required): Damaged when the page labels the part so, with the defect in description. Null otherwise.
- `list_price` (number | null, required): The MRP the page strikes through. Null when the price is the MRP.
- `availability` (string | null, required): The stock line (144 in stock, Currently Unavailable), else the delivery line.
- `review_count` (integer | null, required): Null: boodmo shows no reviews of parts.
- `shipping_price` (number | null, required): 0 when the page says delivery is free. Null when it is not: the page shows no amount.
- `fits` (array | null, optional): The car models of the page's compatibility table. Null when the table did not load.
- `brand` (string, optional)
- `badges` (array, optional)
- `offers` (array, optional): Every seller's offer the page loads, the one of price first.
- `origin` (string, optional): OEM or Aftermarket.
- `seller` (object | null, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `part_class` (string | null, optional): The kind of part, for example Oil Filter.
- `description` (string | null, optional)
- `part_number` (string, optional): As the page writes it: boodmo masks the middle.
- `pack_quantity` (integer | null, optional): How many pieces are sold together.
- `discount_label` (string | null, optional)
- `stock_quantity` (integer | null, optional)
- `delivery_charge` (number | null, optional): The delivery charge the site's data holds for this offer, in rupees, which the page does not draw.
- `image_is_generic` (boolean, optional): True when the picture is of the kind of part, not of this one (the page says it is shown for representation only).
- `replacements_label` (string | null, optional): The page's line on parts that replace this one, for example Replacements from ₹125.

## FAQ

### What does "Get boodmo car part" do?

Fetch one car part from boodmo.com, the Indian marketplace for car spare parts, by its page URL or its id. Returns name, brand, part number (boodmo masks its middle), origin (OEM or Aftermarket), price in rupees and the struck-through MRP, discount, pictures, stock line, delivery line, badges, seller and its rating, every seller's offer, attributes, description and the car models it fits. zipCode sets an Indian pincode to deliver to: the delivery time, and the offer boodmo puts first, are then for that place, which ships_to names. Without it, the page gives only the time to dispatch. shipping_price is 0 when the page says delivery is free, and null when it is not, as the page then shows no amount; delivery_charge gives the amount the site holds for it. boodmo shows no customer reviews of parts, so rating and review_count are null. A part with no seller returns a null price and the page's words in availability. An unknown id fails with an error that says so.

### How do I automatically get boodmo car part on boodmo.com?

Ask an AI agent connected to Reduck to run reduck/boodmo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boodmo.com/get-product

### Is there a boodmo.com API to get boodmo car part?

You do not need one. "Get boodmo car part" drives the real boodmo.com pages in a browser, so it works whether or not boodmo.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, fits, name, brand, price, badges, coupon, images, offers, origin, rating, seller, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, part_class, description, part_number, availability, review_count, pack_quantity, discount_label, shipping_price, stock_quantity, delivery_charge, image_is_generic, replacements_label.

### Do I need to be logged in to boodmo.com?

No. It only uses pages of boodmo.com that are reachable without signing in.

### Does it change anything on boodmo.com, or only read data?

It only reads. It looks things up on boodmo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boodmo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boodmo.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boodmo.com/get-product
