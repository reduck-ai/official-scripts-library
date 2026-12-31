# Get CASETiFY product

Automatically get CASETiFY product on casetify.com. Read one product page of CASETiFY (casetify.com), the shop for phone cases and tech accessories, from its URL (Search CASETiFY products and List CASETiFY deals give it): name, case type, device, artist or brand, price and struck-through price, stock line, delivery line, rating, reviews on the page, pictures, the options the page offers with the selected ones, every variant for the selected device with its price, and the text of its description and details. The URL names a variant after its #: without it, the page picks one, and url and item_option_id say which was read. The rating and the reviews are those of the type of product (the case), as the page shows them, for all its designs. coupon gives the shop's discount code in the page's words, and is null for a product that discount codes exclude, such as many co-lab designs. A page of the site's design tool (customizer) gives the price, the device and the case type only. Prices and currency are those of the country the browser is in: store_country names it, and the site has no picker to change it. A page that no longer exists fails with an error that says so.

- Site: casetify.com
- Address: `reduck/casetify.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casetify.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casetify.com/get-product
```

## Input

- `url` (string, required): The URL of the product page, with the variant after its # when it has one, for example https://www.casetify.com/product/screen-protector#16011776.

## Output

- `id` (string | null, required): The site's id of the design. Null on a page of the design tool.
- `url` (string, required): The page of the variant read.
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The announcement of the page that gives a discount code. Null when there is none, or when product_message says the product is excluded.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no place.
- `condition` (string | null, required): Null: the page states none.
- `list_price` (number | null, required): The struck-through price. Null when the page strikes none.
- `availability` (string | null, required): The stock line of the page.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page marks the product as free shipping. Null when it shows no delivery price.
- `by` (string | null, optional): The artist or brand line of the page.
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `device` (string | null, optional)
- `details` (array, optional): The sections of the page, such as Description and Product Details.
- `devices` (array, optional): The devices the design is made for. Empty when the page has no such list.
- `options` (array, optional)
- `reviews` (array, optional): The first reviews the page loads, best rated first.
- `set_items` (array, optional): The products of a set. Empty for a single product.
- `tax_label` (string | null, optional)
- `price_text` (string | null, optional)
- `promotions` (array, optional): The announcements in the bar at the top of the page.
- `variations` (array, optional): The variants of the design for the selected device. Empty when the page has no such list.
- `product_type` (string | null, optional)
- `store_country` (string | null, optional): The country (code) whose prices the site shows, which it takes from the browser's address.
- `item_option_id` (string | null, optional): The site's id of the variant read (device, type, colour).
- `product_message` (string | null, optional): The notice above the buy button, for example that promotions exclude the product.
- `reviews_summary` (string | null, optional)
- `rating_breakdown` (object | null, optional): The number of reviews per star.

## FAQ

### What does "Get CASETiFY product" do?

Read one product page of CASETiFY (casetify.com), the shop for phone cases and tech accessories, from its URL (Search CASETiFY products and List CASETiFY deals give it): name, case type, device, artist or brand, price and struck-through price, stock line, delivery line, rating, reviews on the page, pictures, the options the page offers with the selected ones, every variant for the selected device with its price, and the text of its description and details. The URL names a variant after its #: without it, the page picks one, and url and item_option_id say which was read. The rating and the reviews are those of the type of product (the case), as the page shows them, for all its designs. coupon gives the shop's discount code in the page's words, and is null for a product that discount codes exclude, such as many co-lab designs. A page of the site's design tool (customizer) gives the price, the device and the case type only. Prices and currency are those of the country the browser is in: store_country names it, and the site has no picker to change it. A page that no longer exists fails with an error that says so.

### How do I automatically get CASETiFY product on casetify.com?

Ask an AI agent connected to Reduck to run reduck/casetify.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casetify.com/get-product

### Is there a casetify.com API to get CASETiFY product?

You do not need one. "Get CASETiFY product" drives the real casetify.com pages in a browser, so it works whether or not casetify.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns by, id, url, name, badge, brand, price, coupon, device, images, rating, details, devices, options, reviews, currency, delivery, ships_to, condition, set_items, tax_label, list_price, price_text, promotions, variations, availability, product_type, review_count, store_country, item_option_id, shipping_price, product_message, reviews_summary, rating_breakdown.

### Do I need to be logged in to casetify.com?

No. It only uses pages of casetify.com that are reachable without signing in.

### Does it change anything on casetify.com, or only read data?

It only reads. It looks things up on casetify.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casetify.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casetify.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casetify.com/get-product
