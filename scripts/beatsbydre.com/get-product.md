# Get Beats by Dre product

Automatically get Beats by Dre product on beatsbydre.com. Read one product of Beats by Dre (www.beatsbydre.com) from its URL, as search-products and list_deals return it (e.g. https://www.beatsbydre.com/headphones/beats-360?sku=MJE34; the sku picks the color). Returns its name, color, SKU, price and price before a discount, currency, pictures, availability, delivery, shipping price, the place the page names, description, breadcrumb, and every color with its SKU and price. country reads the same product in the store of another country of the site's list, in its language and currency. The site has no choice of postcode, and shows no rating, review, coupon or condition: these fields are null. A URL that is not a product page, a sku the product does not have, and the link of a product no longer sold that opens another product each fail with a user error that says so.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/get-product
```

## Input

- `url` (string, required): Product page on www.beatsbydre.com, as search-products and list_deals return it, e.g. https://www.beatsbydre.com/headphones/beats-360?sku=MJE34. The sku picks the color; without it, the page's default color.
- `country` (string, optional): A country code (GB) to read the product in the store of that country, from the site's country list: US, BR, CA, MX, BE, DE, ES, FR, IN, IE, IT, NL, AT, CH, SE, GB, AU, JP, KR, SG, HK, TW. Default: the store of the url, the US one when it names none.

## Output

- `sku` (string | null, required)
- `url` (string, required): The product page the site opens, with the color read.
- `name` (string | null, required)
- `price` (number | null, required): The price to pay for the color read, in currency. Null when the page shows none.
- `coupon` (string | null, required): Null: the site shows no coupon on its products.
- `images` (array, required): The pictures of the gallery for the color read, main one first.
- `rating` (number | null, required): Null: the site shows no rating.
- `currency` (string | null, required): ISO 4217 code of price and list_price. Null when price is null.
- `delivery` (string | null, required): The delivery line of the page, in its words.
- `ships_to` (string | null, required): The country the page names as its location, in its words, e.g. "United States" or "UK".
- `condition` (string | null, required): Null: the site states no condition.
- `list_price` (number | null, required): The price the page strikes through beside price. Null when not reduced.
- `availability` (string | null, required): In the page's words: its delivery line when the color can be bought, else its stock line.
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): 0 when the page says delivery is free. Null when it gives no delivery price.
- `color` (string | null, optional)
- `colors` (array, optional): Every color of the product, in the page's order.
- `in_stock` (boolean | null, optional): False when the page does not let the shopper buy this color.
- `subtitle` (string | null, optional): The line under the name, e.g. "Iconic Sound".
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `price_description` (string | null, optional): What the page writes under the price of a reduced product. Null when it writes nothing.

## FAQ

### What does "Get Beats by Dre product" do?

Read one product of Beats by Dre (www.beatsbydre.com) from its URL, as search-products and list_deals return it (e.g. https://www.beatsbydre.com/headphones/beats-360?sku=MJE34; the sku picks the color). Returns its name, color, SKU, price and price before a discount, currency, pictures, availability, delivery, shipping price, the place the page names, description, breadcrumb, and every color with its SKU and price. country reads the same product in the store of another country of the site's list, in its language and currency. The site has no choice of postcode, and shows no rating, review, coupon or condition: these fields are null. A URL that is not a product page, a sku the product does not have, and the link of a product no longer sold that opens another product each fail with a user error that says so.

### How do I automatically get Beats by Dre product on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/get-product

### Is there a beatsbydre.com API to get Beats by Dre product?

You do not need one. "Get Beats by Dre product" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns sku, url, name, color, price, colors, coupon, images, rating, currency, delivery, in_stock, ships_to, subtitle, condition, image_url, breadcrumb, list_price, price_text, description, availability, review_count, shipping_price, price_description.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It only reads. It looks things up on beatsbydre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/get-product
