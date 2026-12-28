# Get AT&T product

Automatically get AT&T product on att.com. Read one product of AT&T's online store from its page URL (a phone, tablet, watch or accessory, as search-products and list_deals return it). Returns its SKU and product id, name, brand, model, colour and capacity, price and price before discount in USD, the page's offer tiles as coupon (what the shopper must do to pay less: a new line, a trade-in, an eligible plan), every pricing option the page offers (installment plan with its monthly price and term, full price) with the trade-in and other promotions of each, stock, rating and review count, pictures, description, key features, breadcrumb, delivery options, and the other variants (colour, capacity) with their URL and stock. An address that is not a product page is refused.

- Site: att.com
- Address: `reduck/att.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/att.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/att.com/get-product
```

## Input

- `url` (string, required): The product page on www.att.com/buy/, as search-products or list_deals return it, for example https://www.att.com/buy/phones/samsung-galaxy-s26-ultra.html.
- `zipCode` (string, optional): A US ZIP code to read delivery and pickup for, as AT&T's location picker takes it. Without it, AT&T picks the place from the visitor's address; ships_to says which.

## Output

- `url` (string, required): The page read.
- `name` (string, required): Name of the variant as the page shows it.
- `coupon` (string | null, required): What the shopper must do to pay less and what it saves, in AT&T's words: each offer tile of the page, its heading then its terms (Get iPhone 17 Pro 256GB for $4.43/mo. Save when you order online. Requires new line & eligible plan...), one per line. Null when the page shows none.
- `images` (array, required): Pictures of the product, main first.
- `offers` (array, required): The offer tiles of the page, in its order.
- `sku_id` (string, required): AT&T SKU id of the variant the page shows.
- `variations` (array, required): Every variant of the product (colour, capacity), the one read included.
- `price_options` (array, required): Each way to pay the page offers.
- `kind` (string | null, optional): accessory, or the device type AT&T gives (smartphone, tablet, watch...).
- `brand` (string | null, optional): Manufacturer.
- `color` (string | null, optional): Colour of the variant.
- `model` (string | null, optional): Model name.
- `price` (number | null, optional): Full price of the variant to buy it outright, in USD, as the full-price option gives it, with no offer.
- `rating` (number | null, optional): Average star rating out of 5.
- `capacity` (string | null, optional): Storage capacity of the variant, as AT&T writes it (256 GB).
- `currency` (string, optional): USD.
- `delivery` (string | null, optional): The first shipping line of the page, in its words (Free shipping: As soon as Dec 24), without the location. Null when the page shows none.
- `features` (array, optional): Key features the page lists.
- `in_stock` (boolean | null, optional): False when AT&T marks the variant out of stock.
- `ships_to` (string | null, optional): The place the page's delivery line names, in its words (El Segundo, CA 90245). Null when the page names none.
- `condition` (string | null, optional): Condition badge of the variant (AT&T Certified Pre-Owned). Null on a new product, which shows none.
- `breadcrumb` (array, optional): Category path of the page.
- `list_price` (number | null, optional): Regular full price the page strikes through, when higher than price.
- `product_id` (string | null, optional): AT&T product id.
- `description` (string | null, optional): Product description.
- `availability` (string | null, optional): The first line of the page's delivery options, in its words (Free shipping: As soon as Dec 24), without the location. Null when the page shows none.
- `review_count` (integer | null, optional): Number of reviews.
- `shipping_price` (number | null, optional): What that shipping line costs in USD: 0 for Free shipping. Null when the page shows no price.
- `delivery_options` (array, optional): Delivery and pickup options of the variant, from the page's data.

## FAQ

### What does "Get AT&T product" do?

Read one product of AT&T's online store from its page URL (a phone, tablet, watch or accessory, as search-products and list_deals return it). Returns its SKU and product id, name, brand, model, colour and capacity, price and price before discount in USD, the page's offer tiles as coupon (what the shopper must do to pay less: a new line, a trade-in, an eligible plan), every pricing option the page offers (installment plan with its monthly price and term, full price) with the trade-in and other promotions of each, stock, rating and review count, pictures, description, key features, breadcrumb, delivery options, and the other variants (colour, capacity) with their URL and stock. An address that is not a product page is refused.

### How do I automatically get AT&T product on att.com?

Ask an AI agent connected to Reduck to run reduck/att.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/get-product

### Is there a att.com API to get AT&T product?

You do not need one. "Get AT&T product" drives the real att.com pages in a browser, so it works whether or not att.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, kind, name, brand, color, model, price, coupon, images, offers, rating, sku_id, capacity, currency, delivery, features, in_stock, ships_to, condition, breadcrumb, list_price, product_id, variations, description, availability, review_count, price_options, shipping_price, delivery_options.

### Do I need to be logged in to att.com?

No. It only uses pages of att.com that are reachable without signing in.

### Does it change anything on att.com, or only read data?

It only reads. It looks things up on att.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/att.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/att.com/get-product
