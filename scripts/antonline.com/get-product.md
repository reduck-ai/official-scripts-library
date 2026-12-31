# Get antonline.com product

Automatically get antonline.com product on antonline.com. Read one antonline.com product page, from its URL (as search-products and list_deals return it) or from its brand and item id. Returns the item id, title, brand, manufacturer part number, UPC, price as the page shows it (null when the site shows the price only in the cart), list price when the page shows one, availability, stock and shipping notes, a purchase note when the site does not sell the item to this browser, badges, breadcrumb, main picture and gallery, key features, the description and the full spec table by section. antonline.com shows no customer rating or reviews.

- Site: antonline.com
- Address: `reduck/antonline.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/antonline.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/antonline.com/get-product
```

## Input

- `id` (string, optional): The antonline.com item number (the last part of a product URL). Needs brand. Not with url.
- `url` (string, optional): The product's antonline.com URL, as search-products and list_deals return it, such as https://www.antonline.com/Lenovo/Computers/Computer_Systems/Notebooks/1550691.
- `brand` (string, optional): The brand as in the site's URLs (first part of a product URL, such as Lenovo or Asus). Only with id.

## Output

- `id` (string, required)
- `url` (string, required): The canonical URL the page declares.
- `name` (string, required): The product's name as the page writes it.
- `price` (number | null, required): Price in US dollars as the page shows it; null when the page shows none (the site then shows it only once the item is in the cart).
- `specs` (array, required)
- `title` (string, required)
- `images` (array, required): The gallery's pictures, main picture first.
- `mpn` (string | null, optional)
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional): A coupon or code to pay less than price; null when the page shows none.
- `rating` (null, optional): Always null: antonline.com shows no customer rating.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line in the page's words: its shipping note and delivery estimate, such as Free Ground Shipping, Estimated Delivery: 1-2 business days, Should arrive by Mon 01/04.
- `features` (array, optional)
- `shipping` (array, optional): Shipping notes the page shows, such as Free Ground Shipping.
- `ships_to` (string | null, optional): The zip code the page's delivery estimate is for (the site guesses it from the visitor's address); null when the page names none.
- `condition` (string | null, optional): The condition the page shows for the item, such as Refurbished; null when it shows none.
- `image_url` (string | null, optional)
- `requested` (string, optional): The URL or brand/id passed in.
- `breadcrumb` (array, optional): Category path, from the brand or first category down.
- `list_price` (number | null, optional): Price before a discount, when the product page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line the page shows, such as In Stock; null when it shows none.
- `review_count` (null, optional): Always null: antonline.com shows no reviews.
- `stock_status` (string | null, optional): The stock note the page shows, such as In Stock.
- `purchase_note` (string | null, optional): What the page says instead of offering the cart, such as Item cannot be purchased at this time.
- `shipping_price` (number | null, optional): What delivery adds to price, in US dollars: 0 when the page says shipping is free; null when it shows no delivery price.
- `offer_availability` (string | null, optional): The availability the page declares for its offer, such as InStock or OutOfStock.

## FAQ

### What does "Get antonline.com product" do?

Read one antonline.com product page, from its URL (as search-products and list_deals return it) or from its brand and item id. Returns the item id, title, brand, manufacturer part number, UPC, price as the page shows it (null when the site shows the price only in the cart), list price when the page shows one, availability, stock and shipping notes, a purchase note when the site does not sell the item to this browser, badges, breadcrumb, main picture and gallery, key features, the description and the full spec table by section. antonline.com shows no customer rating or reviews.

### How do I automatically get antonline.com product on antonline.com?

Ask an AI agent connected to Reduck to run reduck/antonline.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/get-product

### Is there a antonline.com API to get antonline.com product?

You do not need one. "Get antonline.com product" drives the real antonline.com pages in a browser, so it works whether or not antonline.com offers an API for this.

### What information do I need to provide?

Optional: id, url, brand.

### What does it return?

It returns id, mpn, upc, url, name, brand, price, specs, title, badges, coupon, images, rating, currency, delivery, features, shipping, ships_to, condition, image_url, requested, breadcrumb, list_price, price_text, description, availability, review_count, stock_status, purchase_note, shipping_price, offer_availability.

### Do I need to be logged in to antonline.com?

No. It only uses pages of antonline.com that are reachable without signing in.

### Does it change anything on antonline.com, or only read data?

It only reads. It looks things up on antonline.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/antonline.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/antonline.com/get-product
